Данный класс служит абстракцией для ридера. Его необходимо реализовать для каждого вида backend

    public abstract class DbReader<TReader>:ControlModule
    {
        protected abstract int CountFieldsInner();

        protected abstract void ReadNextInner();

        protected abstract object GetValueInner(int index);

        protected abstract object GetValueInner(string index);

        protected abstract bool IsValidRead();

        protected abstract void StartInner();
    }