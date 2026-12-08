---
title: 学习clojure中的lazy-seq
date: 2024-12-08 21:00:00
---
clojure是一个部分惰性的语言。它体现在处理序列类型的方式。而序列类型是clojure集合的一种抽象。
`lazy-seq`是创建惰性序列的API。


## 定义
[lazy-seq的文档](https://clojuredocs.org/clojure.core/lazy-seq):
> (lazy-seq & body)


> Takes a body of expressions that returns an ISeq or nil, and yields
a Seqable object that will invoke the body only the first time seq
is called, and will cache the result and return it on all subsequent
seq calls. See also - realized?

> 它接收一个表达式序列body，body应该返回一个ISeq或nil，lazy-seq会返回一个Seqable对象，在第一次对它进行调用seq时body会被调用，然后将结果缓存起来，后续再次调用seq时直接返回缓存结果。

`lazy-seq`的[定义](https://github.com/clojure/clojure/blob/master/src/clj/clojure/core.clj)：
```clojure
;; 去掉了元数据
(defmacro lazy-seq [& body]
  (list 'new 'clojure.lang.LazySeq (list* fn* [] body)))    

```
lazy-seq是一个宏，它的参数是一个序列，返回一个form：`(new clojure.lang.LazySeq (fn* [] ...))`  
注意，lazy-seq用list和list\*来构造form，list返回clojure.lang.PersistentList，而list*返回clojure.lang.Cons。但它们都是seq:
```clojure
;; List是序列
(seq? (list 1 2)) ;=> true
;; Cons是序列
(seq? (cons + '(2))) ;=> true
;; = 比较集合值?
(= (list* + '(2))
   (list + 2)
   (cons + '(2))) ;=> true
```

通过定义，我们可以得知：
* clojure的form是由序列来构造，而不仅仅是list。
* 这里之所以同时用到list*，只是因为list\*最后一个参数是接收一个序列，而body是一个序列。
* lazy-seq是创建一个`clojure.lang.LazySeq`对象，`(fn [] 表达式序列)`作为其构造器参数

## 基本表现
lazy-seq与序列API有着联系。我们来验证文档中lazy-seq的表现：
```clojure
(seq? (range 10000000)) ;=> true
(def lz (lazy-seq (println "realize") (range 10000000)))
(type lz) ;=> clojure.lang.LazySeq
(realized? lz) ;=> false
(def xs (seq lz)) ;=> 调用seq输出了 realized
(realized? lz) ;=> true
(type xs) ;=> clojure.lang.LongRange
;测试再次调用seq
(seq lz) ;=> (0 1 2 ...) 无打印
;; 测试是否是同一个对象
(identical? xs (seq lz)) ;=> true
```
结果符合文档所述:
* 懒求值，通过realized?观测。
* seq导致body调用。
* 缓存body求值结果。

### *realize*流程
为了精确得到其流程，我们可以去看源码，在[jvm/clojure/lang/LazySeq.java](https://github.com/clojure/clojure/blob/master/src/jvm/clojure/lang/LazySeq.java)中：
```java
public final class LazySeq extends Obj implements ISeq, Sequential, List, IPending, IHashEq{
    private transient IFn fn;
    private Object sv;
    private ISeq s;
    private volatile Lock lock;

    public LazySeq(IFn f){
        fn = f;
        lock = new ReentrantLock();
    }

    public final ISeq seq(){
        if(lock != null)
            realize();
        return s;
    }

    public Object first(){
        seq();
        if(s == null)
            return null;
        return s.first();
    }

    public ISeq next(){
        seq();
        if(s == null)
            return null;
        return s.next();	
    }

    public ISeq more(){
        seq();
        if(s == null)
            return PersistentList.EMPTY;
        return s.more();
    }

    public boolean isRealized(){
        return lock == null;
    }
    // 省略很多...
}
```
通过此类定义得知：
* 它是序列(ISeq)，是一个顺序集合，也是一个IPending(实现了`boolean isRealized()`)
* 它内部持有一个ISeq `s`
* 唯一公开构造器，接收一个fn，这个fn也就是clojure函数lazy-seq的参数包装成函数的一个表达式序列
* seq会调用realize、而first、next、more会调用seq。所以不只是seq会触发realize，我们也会通过其它API间接调用realize。通过搜索源码realize的所有调用处，得知这些函数调用了它，包括但不限于：first、next、more、count、cons、equiv、Object.hashCode、Object.equals、List.toArray、List.isEmpty、List.contains、List.indexOf。也就是说，当直接或间接调用这些API时，都会触发realize过程。
* 在实现内部，`lock==null`表示已经realized


继续看相关realize的定义：
```java
// MUST be locked when called!
final private void force() {
	if (fn != null) {
		sv = fn.invoke();
		fn = null;
	}
}

final private Object sval() {
    Lock l = lock;
    if(l != null) {
        l.lock();
        try {
            //must re-examine under lock
            if(lock != null) { //unrealized
                force();
                return sv;
            }
        } finally {
            l.unlock();
        }
    }
    // realized, read of lock above guarantees visibility of s
    return s;
}

final private Object unwrap(Object ls){
    while(ls instanceof LazySeq) {
        ls = ((LazySeq) ls).sval();
        }
    return ls;
}

final private void realize() {
	Lock l = lock;
	if(l != null) {
		l.lock();
		try {
            //must re-examine under lock
            if(lock != null) {
                force();
                Object ls = sv;
                sv = null;
                if(ls instanceof LazySeq)
                    ls = unwrap(ls);
                s = RT.seq(ls);
                lock = null;
                }
		    }
        finally {
			l.unlock();
		}
	}
}
```

解释：
* force执行对fn (body)进行调用，lock保证在多线程下fn只执行一次。
* sval，当从unrealized到realized状态时，返回调用fn返回的值，否则返回内部持有的ISeq `s`
* unwrap做解包嵌套的LazySeq对象，可能是应对不必要的lazy-seq调用嵌套
* realize首先做force，得到了sv，然后判断sv是否为另一个LazySeq，如果是则解包。最后再做一个seq(sv)的调用，保证sv是一个ISeq。然后将将它存储到ISeq `s`中作为lazy-seq realize的缓存。
* 有趣的一些点：在realize中，局部变量ls是最后解包的结果，因此要单独定义它，在用sv初始化它之后，sv就会设为null让GC处理。s则是最终得到的序列。
