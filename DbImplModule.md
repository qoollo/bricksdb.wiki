Данный класс служит механизмом для общения с backend. Создаёт подключение к backend, выполняет запрос к нему и создаёт ридер. Существует наследник, создающий пул подключений к backend - DbImplModuleWithPool

    abstract class DbImplModule<TCommand, TConnection, TReader> 
        : ControlModule where TConnection : class
    {
        public abstract RemoteResult ExecuteNonQuery(TCommand command);

        public abstract DbReader<TReader> CreateReader(TCommand command);

        public abstract RentedElementMonitor<TConnection> RentConnectionInner();
    } 