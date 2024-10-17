# Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik způsobů, jak ukládat data v aplikacích. Každá z těchto metod je vhodná pro různé scénáře, ať už jde o malé množství dat, komplexní databáze nebo ukládání dat na cloud. Níže uvádím přehled těch nejběžnějších možností, včetně krátkých ukázek kódu pro každou z nich.

## 1. SharedPreferences

SharedPreferences je ideální pro ukládání jednoduchých dat v páru klíč-hodnota, například uživatelských nastavení nebo stavů přepínačů.
Například:
```kotlin
val sharedPreferences = getSharedPreferences("MyPreferences", Context.MODE_PRIVATE)
val editor = sharedPreferences.edit()
editor.putString("username", "JohnDoe")
editor.putBoolean("loggedIn", true)
editor.apply()
```

SharedPreferences ukládají data ve formátu XML a jsou dostupné v rámci celé aplikace. Tento způsob je vhodný pro malé množství dat.

**Zdroj:** [Android Developers - SharedPreferences](https://developer.android.com/training/data-storage/shared-preferences#kotlin)

## 2. Internal Storage
Internal Storage umožňuje ukládání soukromých dat přímo do interní paměti zařízení. Tato data jsou dostupná pouze pro aplikaci.

Například:
```kotlin
val filename = "myfile.txt"
val fileContents = "Hello, World!"
openFileOutput(filename, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}
```

Data uložená v interní paměti jsou bezpečnější, protože jsou přístupná pouze vaší aplikaci a zůstanou uložena i po restartu zařízení.

**Zdroj:** [Android Developers - Internal Storage](https://developer.android.com/training/data-storage/app-specific#internal-storage)

## 3. External Storage
Externí úložiště umožňuje ukládání větších objemů dat, které jsou dostupné i mimo aplikaci (například pro uživatele prostřednictvím **File Manageru**).

Například:
```kotlin
val externalFile = File(getExternalFilesDir(null), "myExternalFile.txt")
externalFile.writeText("Data uložená v externím úložišti.")
```
Používání externího úložiště vyžaduje oprávnění od uživatele a je vhodné pro ukládání mediálních souborů, jako jsou obrázky nebo videa.

**Zdroj:** [Android Developers - External Storage](https://developer.android.com/training/data-storage#external-storage)

## 4. SQLite
SQLite je integrovaná relační databáze, která umožňuje ukládání strukturovaných dat přímo v zařízení.

Například:
```kotlin
val dbHelper = object : SQLiteOpenHelper(context, "MyDatabase.db", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
    }
    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS users")
        onCreate(db)
    }
}
val db = dbHelper.writableDatabase
val contentValues = ContentValues().apply {
    put("name", "John Doe")
}
db.insert("users", null, contentValues)

```
SQLite je skvělá pro aplikace, které vyžadují práci s relačními databázemi bez nutnosti připojení k síti.

**Zdroj:** [Android Developers - SQLite Databases](https://developer.android.com/training/data-storage/sqlite)

## 5. Room Database
Room je abstraktní vrstva nad SQLite, která usnadňuje práci s databázemi díky objektově-relačnímu mapování (ORM).

Například:
```kotlin
@Entity
data class User(
    @PrimaryKey val id: Int,
    val name: String
)

@Dao
interface UserDao {
    @Insert
    fun insert(user: User)

    @Query("SELECT * FROM user WHERE id = :id")
    fun getUserById(id: Int): User
}

@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}

val db = Room.databaseBuilder(
    context,
    AppDatabase::class.java, "database-name"
).build()

```
Room nabízí čistší a bezpečnější práci s databázemi v porovnání s přímým používáním SQLite.

**Zdroj:** [Android Developers - Room](https://developer.android.com/training/data-storage/room)

## 6. Content Providers

Content Providers umožňují sdílení dat mezi aplikacemi. Tato metoda je vhodná pro aplikace, které potřebují data exportovat nebo importovat z jiných aplikací.

Například:
```kotlin
val uri = Uri.parse("content://com.example.app.provider/users")
val cursor = contentResolver.query(uri, null, null, null, null)
cursor?.use {
    while (it.moveToNext()) {
        val userName = it.getString(it.getColumnIndexOrThrow("name"))
    }
}
```
Content Providers jsou užitečné pro práci s daty, která mohou být sdílena napříč aplikacemi.

**Zdroj:** [Android Developers - Content Providers](https://developer.android.com/guide/topics/providers/content-providers)

## 7. DataStore

DataStore je moderní řešení pro ukládání jednoduchých dat v párech klíč-hodnota. Je navrženo jako náhrada za SharedPreferences a nabízí asynchronní ukládání.

Například:
```kotlin
val dataStore: DataStore<Preferences> = context.createDataStore(name = "settings")
val EXAMPLE_KEY = stringPreferencesKey("example_key")
runBlocking {
    dataStore.edit { preferences ->
        preferences[EXAMPLE_KEY] = "Hello, DataStore!"
    }
}
```
DataStore je výkonnější a bezpečnější než SharedPreferences, zvláště při práci s větším množstvím dat.

**Zdroj:** [Android Developers - DataStore](https://developer.android.com/topic/libraries/architecture/datastore)

## 8. Cloud-based storage

Pro aplikace, které potřebují synchronizovat data mezi různými zařízeními nebo zálohovat data na server, lze využít cloudová úložiště, jako je [Firebase](https://firebase.google.com/) nebo [Google Cloud](https://cloud.google.com/).

Například:
```kotlin
val storage = Firebase.storage
val storageRef = storage.reference
val file = Uri.fromFile(File("path/to/images/rivers.jpg"))
val riversRef = storageRef.child("images/rivers.jpg")
riversRef.putFile(file)
    .addOnSuccessListener {
        // Úspěšně nahráno
    }
    .addOnFailureListener {
        // Chyba při nahrávání
    }
```
Cloudová úložiště jsou vhodná pro aplikace, které pracují s velkým množstvím dat nebo potřebují synchronizaci mezi více zařízeními.

**Zdroj:** [Firebase Cloud Storage](https://firebase.google.com/docs/storage/android/upload-files)

# Další možnosti ukládání dat

## 9. Encrypted SharedPreferences

Tato metoda je podobná klasickým SharedPreferences, ale přidává šifrování dat, čímž zvyšuje bezpečnost citlivých informací, jako jsou přihlašovací údaje nebo tokeny.

Například:
```java
 MasterKey masterKey = new MasterKey.Builder(context)
     .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
     .build();

 SharedPreferences sharedPreferences = EncryptedSharedPreferences.create(
     context,
     "secret_shared_prefs",
     masterKey,
     EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
     EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
 );

 // use the shared preferences and editor as you normally would
 SharedPreferences.Editor editor = sharedPreferences.edit();
```

Tato metoda je ideální pro aplikace, které pracují s citlivými údaji a potřebují vyšší úroveň zabezpečení.

**Zdroj:** [Android Developers - EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences)

## 10. Cache Storage (Cache Directory)

Cache je dočasné úložiště, které umožňuje ukládání dat, která mohou být snadno a rychle obnovena, jako například obrázky nebo soubory [json (JavaScript Object Notation)](https://cs.wikipedia.org/wiki/JavaScript_Object_Notation). Data v cache mohou být odstraněna systémem, pokud zařízení potřebuje uvolnit paměť.

Například:
```kotlin
object FileUtil {

        fun createAndWriteToCache(context: Context, fileName: String, data: String, isSuccess: (Boolean) -> (Unit)) {

            val cacheDir: File = context.cacheDir
            val myFile = File(cacheDir, fileName)

            try {
                BufferedOutputStream(FileOutputStream(myFile)).use { bos ->
                    bos.write(data.toByteArray())
                    isSuccess(true)
                }
            } catch (e: IOException) {
                e.printStackTrace()
                isSuccess(false)
            }
        }
    }
```

Cache úložiště je vhodné pro data, která nejsou kritická a mohou být obnovena z jiného zdroje.

**Zdroj:** [Medium - Store Data in Cache directory](https://medium.com/@devarshbhalara3072/store-data-in-cache-directory-android-kotlin-a11c6cad2b61)

## 11. Proto DataStore

Proto DataStore je alternativní metoda k klasickému DataStore pro ukládání strukturovaných dat pomocí protokolů ([Protocol Buffers](https://protobuf.dev/)). Tato metoda umožňuje efektivnější serializaci a je vhodná pro komplexnější strukturovaná data.

Například:
```kotlin
val dataStore = context.createDataStore(
    fileName = "user_prefs.pb",
    serializer = UserPreferencesSerializer
)

val userPreferences = dataStore.data.first()
```

Tato metoda je užitečná, pokud potřebujete ukládat strukturovaná data a chcete optimalizovat serializaci a výkon.

**Zdroj:** [Android Developers - Proto DataStore](https://developer.android.com/topic/libraries/architecture/datastore)

# Přehled o volbě vhodného úložiště

Správný výběr metody ukládání dat závisí na požadavcích aplikace. Zde je průvodce, který pomůže vývojářům při rozhodování:

- **Bezpečnost**: Pokud aplikace pracuje s citlivými údaji (např. přihlašovací údaje), doporučuje se použít **Encrypted SharedPreferences** nebo **Room** s šifrováním.
- **Výkon**: Pro rychlý přístup k datům, která nejsou velká nebo složitá, je **SharedPreferences** nebo **DataStore** dobrou volbou.
- **Synchronizace dat**: Pokud aplikace potřebuje synchronizaci mezi zařízeními, doporučuje se použít **Cloud-based storage**, například Firebase nebo Google Cloud.
- **Kapacita dat**: Pokud aplikace pracuje s velkými objemy dat, například obrázky nebo video soubory, **External Storage** je nejvhodnější možností.

Výběr vhodného úložiště by měl být proveden na základě těchto faktorů, aby byla aplikace optimalizována z hlediska výkonu a bezpečnosti.

---

# Tabulka srovnání

V tabulce níže je vybráno pár způsobů ukládání, které autora zrovna napadly. Srovnány jsou dle pár kritérií a obsahují subjektivní pohled autora. Samozřejmě jsou možné i jiné názory a připomínky – pokud máte nějaké vlastní zkušenosti, klidně se o ně podělte.

| Metoda                 | Rychlost | Velikost dat      | Zabezpečení               | Snadnost implementace |
|------------------------|----------|-------------------|---------------------------|-----------------------|
| SharedPreferences       | Vysoká   | Malá               | Nízká                      | Jednoduchá            |
| Encrypted SharedPreferences | Střední  | Malá               | Vysoká                      | Střední               |
| Internal Storage        | Vysoká   | Střední            | Vysoká                      | Jednoduchá            |
| External Storage        | Střední  | Velká              | Nízká (pokud není šifrováno)| Střední               |
| SQLite                  | Střední  | Střední až velká   | Vysoká (s šifrováním)       | Složitější            |
| Room Database           | Střední  | Střední až velká   | Vysoká (s šifrováním)       | Střední               |
| DataStore               | Vysoká   | Malá               | Střední                    | Střední               |
| Cloud-based storage     | Závisí na síti | Velká      | Závisí na implementaci      | Střední               |

---

# Best practices (autorovy osvědčené postupy)

Při práci s ukládáním dat v Android aplikacích je důležité dodržovat následující principy, které se autorovi při vývoji mobilních aplikací (nejen v androidu) staly užitečnými:

1. **Správa oprávnění**: Při použití externího úložiště nebo přístupu k citlivým datům vždy zajistěte, že aplikace správně požádá o oprávnění, aby uživatel věděl, proč jsou jeho data potřebná.
   
2. **Optimalizace výkonu**: Ukládejte pouze to, co je nezbytné, a zvažte možnost ukládat méně kritická data do cache pro rychlý přístup. Například obrázky nebo dočasné soubory ukládejte do cache úložiště.

3. **Bezpečnost**: Při práci s citlivými údaji (např. hesly, osobními informacemi) vždy používejte šifrované metody ukládání dat, jako je **Encrypted SharedPreferences** nebo šifrovaná databáze Room.

4. **Zálohování a obnova dat**: Pokud je aplikace náchylná na ztrátu dat (např. při odinstalování nebo aktualizaci), implementujte možnost zálohování dat (např. pomocí cloudového úložiště), aby uživatel nepřišel o svá důležitá data.

5. **Práce s velkým množstvím dat**: Pokud aplikace pracuje s velkými datovými sadami, vždy používejte efektivní metody, jako je **SQLite** nebo **Room**, které jsou optimalizované pro práci s velkými objemy strukturovaných dat.

Důležité je říci, že všechny poznatky a informace, které jsou k vidění výše, jsou pouze subjektivními názory autora této stránky. Jakékoliv nesrovnalosti či odlišné názory jsou zcela normální. 


