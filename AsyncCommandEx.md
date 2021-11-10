# AsyncCommandEx

This page contains documentation and examples for AsyncCommandEx
## Constructors
 ` public AsyncCommandEx(Func<TParameterType, Task> action, Expression<Func<TViewModelType,bool>> canExecuteExpression, WeakReference<TViewModelType> target,
            Action<Exception> onException = null,
            bool continueInTheSameContext = true, bool allowMultipleExecutions = true)` 