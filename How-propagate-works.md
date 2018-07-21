## Result

```
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - The sink specialinvoke $r1.<omuomugin.io.exprmentsandbox.model.Task: void <init>(java.lang.String,boolean,java.lang.String,java.lang.String)>("name", 1, $r2, "comment") in method <omuomugin.io.exprmentsandbox.datasource.MockCreator: omuomugin.io.exprmentsandbox.model.Task createNull()> was called with values from the following sources:
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - - $r2 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.datasource.MockCreator: omuomugin.io.exprmentsandbox.model.Task createNull()>
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - The sink specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint5(java.lang.String)>($r4) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - - $r4 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - The sink specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint6(java.lang.String)>($r4) in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)> was called with values from the following sources:
[main] INFO soot.jimple.infoflow.android.SetupApplication$InPlaceInfoflow - - $r4 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>() in method <omuomugin.io.exprmentsandbox.MainActivity: void onCreate(android.os.Bundle)>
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
sourceVal : zero(null_type) <+length> | >>
target : $r2 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>()
targetVal : zero(null_type) <+length> | >>
```

2. 
```
sourceVal : zero(null_type) <+length> | >>
target : $r4 = staticinvoke <omuomugin.io.exprmentsandbox.expr.ExprUtilKt: java.lang.String assignNull()>()
targetVal : zero(null_type) <+length> | >>
```

3. 
```
sourceVal : zero(null_type) <+length> | >>
target : specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint5(java.lang.String)>($r4)
targetVal : $r4(java.lang.String) * <+length> | >>
```

4. 
```
sourceVal : zero(null_type) <+length> | >>
target : specialinvoke $r0.<omuomugin.io.exprmentsandbox.MainActivity: void dummyPrint6(java.lang.String)>($r4)
targetVal : $r4(java.lang.String) * <+length> | >>
```

5. 
```
sourceVal : zero(null_type) <+length> | >>
target : return
targetVal : return
```