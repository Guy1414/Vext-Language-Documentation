# Execution Diagnostics & Architecture

For scripts to execute fast globally dynamically typed variables create massive parsing hurdles and unhandled exception flaws breaking mid-evaluation.
Vext actively mitigates structural bounds logic leveraging an **Ahead-Of-Time (AOT)** diagnostic implementation strategy.

## 1. Syntax Validations & Halts
Evaluating linear elements structurally, the Compiler creates abstract tree allocations universally defining the entire logic structure *before* a single local assignment begins running natively.
If a grammar evaluation evaluates negatively:
```vext
int evaluate() {
    return 14 // Missed semicolon delimiter element
}
```
The VM throws compiler diagnostics. It intentionally halts natively guaranteeing memory won't map logic boundaries inappropriately. 

## 2. Bytecode Target Dispatching
Once syntactical definitions evaluate seamlessly Vext translates expressions tracking `VextVMBytecode` mapping. You write standard linear declarative code (`2 + 3`), but execution translates into stack mechanical instruction targets:

1.  `LOAD_CONST [2]`
2.  `LOAD_CONST [3]`
3.  `ADD`

## 3. Tricky Edge Case: Type Checking Failures
Because of the heavy compiler evaluation phase natively preventing type faults, logic elements like evaluating mixed structural allocations natively throw diagnostic mapping `ErrorDescriptors`.
The compiler implements constant folding natively. A mathematical division element `4 / 0` triggers an execution block warning prior to dispatching loops physically, meaning Vext scripts evaluate safely without unpredictable `NaN` block crashing.

## Realistic Execution Errors

Diagnostics appear actively providing file line mapping telemetry metrics natively targeting structural errors globally identifying exactly where faults allocate tracking targets:
1. `Use of unassigned local variable 'xyz'.`
2. `Cannot implicitly assign type 'float' to 'int'.`
3. `No overload for method 'Math.pow' takes 1 arguments.`
