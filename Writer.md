Поскольку Writer не зависит от конечного хранилища, то его реализация состоит из двух частей: реализация под каждый вид backend и реализация хранимых таблиц для каждого из пользовательских таблиц.

1. Реализация для одного типа backend.

Writer оперирует  следующими сущностями:
- подключение к backend;
- команда к backend;
- ридер из backend.


Для работы с этими сущностями необходимо реализовать класс DbImplModule или его наследника DbImplModuleWithPool

    abstract class DbImplModule<TCommand, TConnection, TReader> 
        : ControlModule where TConnection : class
    {
        public abstract RemoteResult ExecuteNonQuery(TCommand command);

        public abstract DbReader<TReader> CreateReader(TCommand command);

        public abstract RentedElementMonitor<TConnection> RentConnectionInner();
    } 