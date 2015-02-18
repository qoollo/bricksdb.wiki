ProxyApi - класс реализующий доступ к системе. Необходимо наследоваться от него и зарегистрировать необходимы таблицы.

    public abstract class ProxyApi : IDisposable
    {
        protected abstract void InnerBuild();
    }

В данном примере регистрируются две таблицы IntTable и DataWithBufferTable. Эти названия должно совпадать именами таблиц, описанными в [[IUserCommandCreator|IUserCommandCreator]] в Writer. Каждая таблица будет иметь интерфейс [[IStorage|IStorage]]


    public class TestGate : ProxyApi
    {
        private IStorage<int, DataWithBuffer> _data;

        public TestGate(NetConfiguration netConfiguration, ProxyConfiguration proxyConfiguration,
            CommonConfiguration commonConfiguration, TimeoutConfiguration timeoutConfiguration)
            : base(netConfiguration, proxyConfiguration, commonConfiguration, timeoutConfiguration)
        {
        }

        public TestGate(NetConfiguration netConfiguration, ProxyConfiguration proxyConfiguration,
            CommonConfiguration commonConfiguration)
            : base(netConfiguration, proxyConfiguration, commonConfiguration)
        {
        }

        public IStorage<int, DataWithBuffer> DataWithBufferTable
        {
            get { return _data; }
        }

        public IStorage<int, int> IntTable
        {
            get { return CallApi<int, int>("IntTable"); }
        }

        protected override void InnerBuild()
        {
            RegistrateApi("IntTable", true, new IntValueHashDataProvider());
            _data = RegistrateApi("DataWithBufferTable", false, new DataWithBufferDataProvider());            
        }
    }