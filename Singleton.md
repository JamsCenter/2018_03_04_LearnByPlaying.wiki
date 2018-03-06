
## Singleton
    public abstract class Singleton<T> where T : new()
    {
        protected static T _singletonInstance;
        public static T I
        {
            get
            {
                if (_singletonInstance == null)
                    _singletonInstance = new T();
                return _singletonInstance;
            }
            set { _singletonInstance = value; }
        }
    }

## How to use

    public class Arguments : Singleton<Arguments>
    {
        public List<string> Lines = new List<string>();
        public string Add(string line) { Lines.Add(line); return line; }
        public int Add(int line) { Lines.Add(""+line ); return line; }
        public void Clear() { Lines.Clear(); }
    }