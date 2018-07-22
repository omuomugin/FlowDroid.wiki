## Result

```
- The sink specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint2(java.lang.String)>($r3) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
- - $r3 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>

- The sink specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint3(java.lang.String)>($r3) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
- - $r3 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>

- The sink $r3 = virtualinvoke $r2.<omuomugin.io.exprmentsandbox.model.Task: java.lang.String getComment()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
- - $r3 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>

- The sink virtualinvoke $r2.<omuomugin.io.exprmentsandbox.model.Task: void setComment(java.lang.String)>($r3) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
- - $r3 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>

- The sink specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint(java.lang.String)>($r3) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
- - $r3 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>
```

## Target Code
```
/**
  * Propagates the flow further down the exploded super graph.
  *
  * @param sourceVal          the source value of the propagated summary edge
  * @param target             the target statement
  * @param targetVal          the target value at the target statement
  * @param relatedCallSite    for call and return flows the related call statement,
  *                           <code>null</code> otherwise (this value is not used within this
  *                           implementation but may be useful for subclasses of
  *                           {@link IFDSSolver})
  * @param isUnbalancedReturn <code>true</code> if this edge is propagating an unbalanced return
  *                           (this value is not used within this implementation but may be
  *                           useful for subclasses of {@link IFDSSolver})
*/
propagate(D sourceVal, N target, D targetVal,
            /* deliberately exposed to clients */ N relatedCallSite,
            /* deliberately exposed to clients */ boolean isUnbalancedReturn)
```

## CallSites
1. 
```
sourceVal : 
target : 
targetVal : 
```

2. 
```
sourceVal : 
target : 
targetVal : 
```

3. 
```
sourceVal : 
target : 
targetVal : 
```

4. 
```
sourceVal : 
target : 
targetVal : 
```

5. 
```
sourceVal : 
target : 
targetVal : 
```