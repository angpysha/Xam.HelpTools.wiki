# AsyncCommandEx

This page contains documentation and examples for AsyncCommandEx
## Constructors
 ` public AsyncCommandEx(Func<TParameterType, Task> action, Expression<Func<TViewModelType,bool>> canExecuteExpression, WeakReference<TViewModelType> target,Action<Exception> onException = null,bool continueInTheSameContext = true, bool allowMultipleExecutions = true)` 

| Parameter  | Description |
| ---------- | ----------- |
| **Func<TParameterType, Task> action** | Delegate for command executor |
| **Expression<Func<TViewModelType,bool>> canExecuteExpression** | Lambda expression for observable canExecute property |
| **WeakReference<TViewModelType> target** | Weak reference for class whcih cointains observable property |
| **Action<Exception> onException = null** | Exception handler |
| **bool continueInTheSameContext = true** | Setup **ConfigureAwait** |
| **bool allowMultipleExecutions = true** | Define if few executors can run at the same time |