### Nedir?
Redis açık kaynak kodlu, memory tabanlı key,value mantığı ile çalışan bir NoSql veritabanıdır. Dizeler, karma değerler, listeler, kümeler, aralık sorgularıyla sıralanmış kümeler, bitmap'ler, hyperloglog'lar ve yarıçap sorguları içeren coğrafi dizinler gibi veri yapılarını destekler.

#### Avantajları
* Açık kaynak kodlu
* CPU kullanımını ve disk kullanımını azaltır 
* Veriye ulaşımı ve veri işleme basit ve hızlıdır
* Birçok yazılım dilini desteklemektedir 

#### Dezavantajları
* Veri güvenliği için bir altyapısı yoktur 

### Kurulum
Redis'i bu [linkten](https://github.com/MSOpenTech/redis/releases) indiriyoruz. Kurulumu yaptığınız adreste redis-server.exe ve redis-cli.exe bizim kullanacağımız programlar. Server'ı windows servisi olarak ekleyip ilerleyeceğiz. 
>Redis"6379" portunu kullanmaktadır. Firewall ayarlarınız kontrol etmeniz gerekebilir. 

Aşağıdaki komutu redis'i kurduğunuz yola göre düzenleyip çalıştırın.
```
sc create Redis start=auto DisplayName=Redis binpath="\"C:\Program Files\Redis\RedisService.exe\" \"C:\Program Files\Redis\redis.conf\""
```
![services](http://acibademweb.com/content/images/2017/05/services.png)

Hizmetler altında redis'i bulup "Başlangıç türü" seçeneğini otomatik yaparsanız, yeniden başlatma işlemleri sonrasında redis otomatik olarak çalışmaya devam edecektir.

### Komutlar
Biz şimdilik strings komutlarını ele alacağız. Diğer komutlara bu [linkten](https://redis.io/commands) ulaşabilirsiniz.

* SET : Anahtar değerine veri eklememizi sağlamaktadır. (SET key "value")
* GET : Anahtar üzerindeki veriye ulaşmamızı sağlamaktadır. (GET key)
* DEL : Anahtar üzerindeki veriyi silmemizi sağlamaktadır. (DEL key)
* EXISTS : Anahtar değerinin varlığını control etmemizi sağlamaktadır. (EXISTS key)
* EXPIRE : Anahtar değerine kullanım süresi atamamızı sağlamaktadır. (Saniye olarak) (EXPIRE key min)
* KEYS : Kayıtlı anahtarlara ulaşmamızı sağlamaktadır. (KEYS *)
* RENAME : Kayıtlı anahtarın adını değiştirmemizi sağlamaktadır. (RENAME key newkey)
* GETRANGE : Anahtar üzerindeki değerin belirli bir sayı aralığındaki verilere ulaşmamızı sağlamaktadır. (GETRANGE key startindex endindex)
* STRLEN : Anahtar üzerindeki değerin karakter uzunluğunu sayısal olarak döner.
* APPEND : Anahtar üzerindeki verinin sonuna, verinin bütünlüğünü bozmadan veri eklememizi sağlar. (APPEND key value)
* MSET : Aynı anda birden fazla anahtar ve değer tanımlamamızı sağlamaktadır. (MSET key value key value key value)
* MGET : Aynı anda birden fazla anahtar değerine ulaşmamızı sağlamaktadır. (MGET key key key)
 * MOVE : Seçilen anahtarı başka bir veritabanı index’ine atmamızı sağlamaktadır.
Önce veritabanı index seçimi yapılır. (select 1, select 0)
 * MOVE key db-index

Şimdi client(redis-cli.exe) programını çalıştırıp komutları aşağıdaki gibi deneyebilirsiniz.
![client](http://acibademweb.com/content/images/2017/05/client.png)

### ASP.NET ve Redis
.Net tarafında redis kullanımı için [ServiceStack](https://servicestack.net/) ve [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis) isimleri örneklerde en çok karşılaştıklarımdı. ServiceStack belli bir oranda sorgulama yapıldıktan sonra ücret istemeye başlıyor deniliyor(*denemedim*). StackExchange. Redis ise ücretsiz. Biz StackExchange.Redis ile ilerliyor olacağız.

StackExchange.Redis'i nuget'ten edinebilirsiniz:
```
PM> Install-Package StackExchange.Redis
```
Bir console application içinde redisi deneyelim; ihtiyacımız olanlar StackExchange.Redis ve Newtonsoft.Json'dır.

Bir "Data" kütüphanesi oluşturup içine 3 adet sınıf ekleyeceğiz;
```csharp
public class CacheHelper
    {
        protected virtual byte[] Serialize(object item)
        {
            var jsonString = JsonConvert.SerializeObject(item);
            return Encoding.UTF8.GetBytes(jsonString);
        }

        protected virtual T Deserialize<T>(string[] serializedObject)
        {
            if (serializedObject == null)
                return default(T);

            string returnString = "[" + string.Join(",", serializedObject) + "]";

            return JsonConvert.DeserializeObject<T>(returnString);
        }
    }
```
```csharp
  public interface ICacheManager
    {
        T Get<T>(string key);

        void Set(string key, object data, int cacheTime);

        bool IsSet(string key);

        bool Remove(string key);

        void RemoveByPattern(string pattern);

        void Clear();
    }
```
```csharp
 public class RedisManager : CacheHelper, ICacheManager
    {
        private static IDatabase _db;
        private const string host = "localhost";
        private static readonly int port = 6379;

        public RedisManager()
        {
            CreateRedisDB();
        }

        private static IDatabase CreateRedisDB()
        {
            if (null == _db)
            {
                ConfigurationOptions option = new ConfigurationOptions();
                option.Ssl = false;
                option.EndPoints.Add(host, port);
                var connect = ConnectionMultiplexer.Connect(option);
                _db = connect.GetDatabase();
            }

            return _db;
        }

        public void Clear()
        {
            var server = _db.Multiplexer.GetServer(host, port);
            foreach (var item in server.Keys())
                _db.KeyDelete(item);
        }

        public T Get<T>(string key)
        {
            var rValue = _db.SetMembers(key);
            if (rValue.Length == 0)
                return default(T);

            var result = Deserialize<T>(rValue.ToStringArray());
            return result;
        }

        public bool IsSet(string key)
        {
            return _db.KeyExists(key);
        }

        public bool Remove(string key)
        {
            return _db.KeyDelete(key);
        }

        public void RemoveByPattern(string pattern)
        {
            var server = _db.Multiplexer.GetServer(host, port);
            foreach (var item in server.Keys(pattern: "*" + pattern + "*"))
                _db.KeyDelete(item);
        }

        public void Set(string key, object data)
        {
            if (data == null)
                return;

            var entryBytes = Serialize(data);
            _db.SetAdd(key, entryBytes);
        }

        public void Set(string key, object data, int cacheTime)
        {
            if (data == null)
                return;

            var entryBytes = Serialize(data);
            _db.SetAdd(key, entryBytes);

            var expiresIn = TimeSpan.FromMinutes(cacheTime);

            if (cacheTime > 0)
                _db.KeyExpire(key, expiresIn);
        }
    }
```

Bir "Model" kütüphanesi oluşturup içerisine "TestLoad" adında bir sınıf ekleyeceğiz.
```csharp
    public class TestLoad
    {
        public int id { get; set; }
        public string guid2 { get; set; }
        public string guid3 { get; set; }
        public string guid4 { get; set; }
    }
```

Uygulama içerisinde ise;
```csharp
    internal class Program
    {
        private static void Main()
        {
            var mg = new RedisManager();
            for (int i = 0; i < 10; i++)
            {
                var model = new TestLoad
                {
                    id = i,
                    guid2 = Guid.NewGuid().ToString("N"),
                    guid3 = Guid.NewGuid().ToString(),
                    guid4 = Guid.NewGuid().ToString("N")
                };
                mg.Set("RedisOrnek", model);
            }

            var results = mg.Get<List<TestLoad>>("RedisOrnek");
            foreach (var item in results)
                Console.WriteLine("id: {0} - guid2: {1}", item.id, item.guid2);

            /*Tüm eklediğimiz datayı çektikten sonra keyi siliyoruz*/
            var result = mg.Remove("RedisOrnek");
            if (result)
                Console.WriteLine("RedisOrnek keyi silindi!");

            Console.WriteLine("Bitti...");
            Console.ReadKey();
        }
    }
```

Web uygulamalarında "Redis Session Provider" için aşağıdaki linkler incelenebilir:

* https://github.com/Azure/aspnet-redis-providers/wiki
* https://www.codeproject.com/Articles/1040453/ASP-NET-Session-State-Management-with-Redis-Local

İyi çalışmalar.