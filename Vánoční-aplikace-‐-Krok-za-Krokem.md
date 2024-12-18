
# Postup tvorby vánoční aplikace krok za krokem

1. **Vytvoření projektu**: Otevřete Android Studio a vytvořte nový projekt, např. s názvem `MyApp017AVanocniAppka`. Zvolte šablonu 'Empty Activity' a nastavte v build.gradle (app) verzi CompileSDK na 35
```kts
android {
    namespace = "com.example.myapp017avanocniappka"
    compileSdk = 35
```

2. **Nastavení hlavní aktivity**: V souboru `MainActivity.kt` nastavte `BottomNavigationView` pro přepínání mezi třemi fragmenty (`GreetingFragment`, `ChristmasTreeFragment`, `SettingsFragment`). Kód pro `BottomNavigationView` obsahuje listener pro výběr fragmentů.
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val bottomNav: BottomNavigationView = findViewById(R.id.bottom_navigation)

        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.nav_host_fragment, GreetingFragment())
                .commit()
        }

        bottomNav.setOnItemSelectedListener { item ->
            val selectedFragment: Fragment = when (item.itemId) {
                R.id.nav_greeting -> GreetingFragment()
                R.id.nav_tree -> ChristmasTreeFragment()
                R.id.nav_settings -> SettingsFragment()
                else -> GreetingFragment()
            }

            supportFragmentManager.beginTransaction()
                .replace(R.id.nav_host_fragment, selectedFragment)
                .commit()
            true
        }
```

3. **Vytvoření XML menu pro navigaci**: Vytvořte soubor `bottom_nav_menu.xml` ve složce `res/menu` s položkami pro jednotlivé fragmenty:

```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:id="@+id/nav_greeting" android:title="Pozdrav" android:icon="@drawable/ic_gift" />
    <item android:id="@+id/nav_tree" android:title="Stromeček" android:icon="@drawable/ic_tree" />
    <item android:id="@+id/nav_settings" android:title="Nastavení" android:icon="@drawable/ic_settings" />
</menu>
```

4. **Vytvoření layoutu `activity_main.xml`**: Zadefinujte `FragmentContainerView` a `BottomNavigationView` pro zobrazení fragmentů a navigace.
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <FrameLayout
        android:id="@+id/nav_host_fragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginBottom="56dp" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_navigation"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:background="?android:attr/windowBackground"
        app:itemIconTint="@color/white"
        app:itemTextColor="@color/white"
        app:menu="@menu/bottom_nav_menu" />

</RelativeLayout>

```

5. **Vytvoření tříd pro fragmenty**: Vytvořte tři třídy `GreetingFragment`, `ChristmasTreeFragment` a `SettingsFragment` rozšiřující `Fragment` třídu.
- ideálně rozdělený do packages, například "fragments"

6. **Nastavení layoutu pro `fragment_greetings.xml`**: Navrhněte layout s prvky:

- `EditText` pro jméno a vlastní zprávu.
- `Spinner` pro výběr obrázků (stromeček, sníh, sobi).
- `ImageView` pro zobrazení vybraného obrázku.
- `TextView` pro odpočet do Vánoc.
- `Button` pro odeslání zprávy a sdílení na sociálních sítích.

7. **Implementace všech funkcí (budeme kontrolovat v dalších krocích) v `GreetingFragment`**: Implementujte odpočet do Vánoc pomocí `CountDownTimer`, zpracování `Spinner` pro změnu obrázků a funkce `sendEmail()` a `shareOnSocialMedia()` pro odeslání a sdílení zpráv.

```kotlin
class GreetingFragment : Fragment(R.layout.fragment_greetings) {
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        val view = inflater.inflate(R.layout.fragment_greetings, container, false)

        val recipientName = view.findViewById<EditText>(R.id.recipientName)
        val customMessage = view.findViewById<EditText>(R.id.customMessage)
        val countdownText = view.findViewById<TextView>(R.id.countdown)
        val imageSpinner = view.findViewById<Spinner>(R.id.imageSpinner)
        val sendButton = view.findViewById<Button>(R.id.sendButton)
        val shareButton = view.findViewById<Button>(R.id.shareButton)
        val chosenImage = view.findViewById<ImageView>(R.id.chosenImage)

        val lottieView = view.findViewById<LottieAnimationView>(R.id.snowfallAnimationView)
        val toggleButton = view.findViewById<Button>(R.id.toggleAnimationButton)

        lottieView.setAnimation(R.raw.snowfall)
        lottieView.loop(true)
        lottieView.playAnimation()

        toggleButton.setOnClickListener {
            if (lottieView.isAnimating) {
                lottieView.pauseAnimation()
            } else {
                lottieView.playAnimation()
            }
        }

        startCountdown(countdownText)

        val imageOptions = listOf("Stromeček", "Sníh", "Sobi")
        val adapter = ArrayAdapter(requireContext(), android.R.layout.simple_spinner_item, imageOptions)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        imageSpinner.adapter = adapter

        imageSpinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
            override fun onItemSelected(parent: AdapterView<*>, view: View?, position: Int, id: Long) {
                when (position) {
                    0 -> chosenImage.setImageDrawable(ContextCompat.getDrawable(requireContext(), R.drawable.christmas_tree))
                    1 -> chosenImage.setImageDrawable(ContextCompat.getDrawable(requireContext(), R.drawable.snow))
                    2 -> chosenImage.setImageDrawable(ContextCompat.getDrawable(requireContext(), R.drawable.reindeer))
                }
            }

            override fun onNothingSelected(p0: AdapterView<*>?) {
                chosenImage.setImageDrawable(ContextCompat.getDrawable(requireContext(), R.drawable.christmas_tree))
            }
        }

        sendButton.setOnClickListener {
            val recipient = recipientName.text.toString()
            val message = customMessage.text.toString()
            sendEmail(recipient, message)
        }

        shareButton.setOnClickListener {
            val recipient = recipientName.text.toString()
            val message = customMessage.text.toString()
            shareOnSocialMedia(recipient, message)
        }

        return view
    }

    private fun startCountdown(countdownTextView: TextView) {
        val christmasDate = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault()).parse("2024-12-25")!!
        val currentDate = Date()

        val countdownTimer = object : CountDownTimer(christmasDate.time - currentDate.time, 1000) {
            override fun onTick(millisUntilFinished: Long) {
                val daysLeft = (millisUntilFinished / (1000 * 60 * 60 * 24)).toInt()
                val hoursLeft = (millisUntilFinished / (1000 * 60 * 60) % 24).toInt()
                val minutesLeft = (millisUntilFinished / (1000 * 60) % 60).toInt()
                val secondsLeft = (millisUntilFinished / 1000 % 60).toInt()

                countdownTextView.text = String.format(
                    Locale.getDefault(),
                    "Zbývá %d dní, %02d hodin, %02d minut a %02d sekund",
                    daysLeft, hoursLeft, minutesLeft, secondsLeft
                )
            }

            override fun onFinish() {
                countdownTextView.text = "Šťastné a veselé Vánoce!"
            }
        }

        countdownTimer.start()
    }

    private fun sendEmail(recipient: String, message: String) {
        val intent = Intent(Intent.ACTION_SEND)
        intent.type = "message/rfc822"
        intent.putExtra(Intent.EXTRA_EMAIL, arrayOf("email@example.com"))
        intent.putExtra(Intent.EXTRA_SUBJECT, "Vánoční přání")
        intent.putExtra(Intent.EXTRA_TEXT, "Ahoj $recipient, $message")
        startActivity(Intent.createChooser(intent, "Odeslat e-mail"))
    }

    private fun shareOnSocialMedia(recipient: String, message: String) {
        val intent = Intent(Intent.ACTION_SEND)
        intent.type = "text/plain"
        intent.putExtra(Intent.EXTRA_TEXT, "Vánoční přání pro $recipient: $message")
        startActivity(Intent.createChooser(intent, "Sdílet"))
    }
}

```

8. **Přidání Lottie animace**: Importujte Lottie knihovnu a přidejte animaci sněžení. Použijte `LottieAnimationView` v layoutu `fragment_greetings.xml`.
```kts
implementation("com.airbnb.android:lottie:5.0.3")
```
9. **Vytvoření layoutu pro `fragment_tree.xml`**: Navrhněte layout s prvky:

- `EditText` pro zadání velikosti stromečku.
- `Button` pro vykreslení stromečku.
- `TextView` pro zobrazení vykresleného stromečku.

10. **Implementace logiky kreslení stromu v `ChristmasTreeFragment`**: Vytvořte funkci `drawTreeWithAnimation()`, která vykreslí stromeček s dekoracemi a animacemi.

```kotlin
private fun drawTreeWithAnimation(size: Int): String {
        val treeBuilder = StringBuilder()

        for (i in 0 until size) {
            val stars = "*".repeat(2 * i + 1)

            val decoratedStars = stars.map { char ->
                if (char == '*') {
                    if (Math.random() > 0.7) {
                        "o"
                    } else {
                        "*"
                    }
                } else {
                    char.toString()
                }
            }.joinToString("")

            treeBuilder.append(decoratedStars).append("\n")
        }

        animateTreeFadeIn()
        startSparkleEffect()

        return treeBuilder.toString()
    }
```

11. **Přidání animace stromu**: Využijte `ObjectAnimator` pro fade-in efekt stromu a `Handler` pro simulaci efektu třpytivých ozdob.
```kotlin
private fun animateTreeFadeIn() {
        val treeTextView = view?.findViewById<TextView>(R.id.treeTextView)
        val fadeIn = ObjectAnimator.ofFloat(treeTextView, "alpha", 0f, 1f)
        fadeIn.duration = 2000
        fadeIn.start()
    }

    private fun startSparkleEffect() {
        val handler = Handler(Looper.getMainLooper())

        val runnable = object : Runnable {
            override fun run() {
                val treeTextView = view?.findViewById<TextView>(R.id.treeTextView)
                val currentText = treeTextView?.text.toString()

                val modifiedText = currentText.replaceFirst("*", if (Math.random() > 0.5) "o" else "*")
                treeTextView?.text = modifiedText

                handler.postDelayed(this, 1000)
            }
        }
        handler.postDelayed(runnable, 1000)
    }
```

12. **Vytvoření layoutu `fragment_settings.xml`**: Navrhněte layout s dvěma `Spinner` prvky pro výběr tématu a jazyka.
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:background="@drawable/christmas_background">

    <TextView
        android:id="@+id/settingsTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Nastavení"
        android:textSize="24sp"
        android:textColor="#FF5733"
        android:textStyle="bold"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vyberte téma"
        android:layout_marginTop="16dp"
        android:textColor="#388E3C"/>

    <Spinner
        android:id="@+id/themeSpinner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vyberte jazyk"
        android:layout_marginTop="16dp"
        android:textColor="#388E3C"/>

    <Spinner
        android:id="@+id/languageSpinner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />
</LinearLayout>

```

13. **Implementace `SettingsFragment`**: Nastavte adaptéry pro `Spinner` a přidejte placeholder logiku pro změnu tématu a jazyka.
```kotlin
class SettingsFragment : Fragment(R.layout.fragment_settings) {

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        val view = inflater.inflate(R.layout.fragment_settings, container, false)

        val themeSpinner = view.findViewById<Spinner>(R.id.themeSpinner)
        val languageSpinner = view.findViewById<Spinner>(R.id.languageSpinner)

        return view
    }
}
```
14. **Přidání obrázků do `res/drawable`**: Přidejte obrázky `christmas_tree.png`, `snow.jpg`, `reindeer.jpg` a ikony `ic_gift.xml`, `ic_tree.xml`, `ic_settings.xml`.

15. **Nastavení přepínání mezi fragmenty v `MainActivity`**: Přidejte listener do `BottomNavigationView` pro zobrazení vybraného fragmentu.
```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val bottomNav: BottomNavigationView = findViewById(R.id.bottom_navigation)

        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.nav_host_fragment, GreetingFragment())
                .commit()
        }

        bottomNav.setOnItemSelectedListener { item ->
            val selectedFragment: Fragment = when (item.itemId) {
                R.id.nav_greeting -> GreetingFragment()
                R.id.nav_tree -> ChristmasTreeFragment()
                R.id.nav_settings -> SettingsFragment()
                else -> GreetingFragment()
            }

            supportFragmentManager.beginTransaction()
                .replace(R.id.nav_host_fragment, selectedFragment)
                .commit()
            true
        }
    }
}
```
16. **Kontrola přidání logiky pro odesílání e-mailu v předchozím kroku**: Implementujte funkci `sendEmail()` v `GreetingFragment` pomocí `Intent.ACTION_SEND`.

```kotlin
private fun sendEmail(recipient: String, message: String) {
        val intent = Intent(Intent.ACTION_SEND)
        intent.type = "message/rfc822"
        intent.putExtra(Intent.EXTRA_EMAIL, arrayOf("email@example.com"))
        intent.putExtra(Intent.EXTRA_SUBJECT, "Vánoční přání")
        intent.putExtra(Intent.EXTRA_TEXT, "Ahoj $recipient, $message")
        startActivity(Intent.createChooser(intent, "Odeslat e-mail"))
    }
```

17. **Opětovné přidání (pro někoho kontrola) funkce sdílení na sociálních sítích**: Vytvořte funkci `shareOnSocialMedia()` pro sdílení textu pomocí intentů.
```kotlin
private fun shareOnSocialMedia(recipient: String, message: String) {
        val intent = Intent(Intent.ACTION_SEND)
        intent.type = "text/plain"
        intent.putExtra(Intent.EXTRA_TEXT, "Vánoční přání pro $recipient: $message")
        startActivity(Intent.createChooser(intent, "Sdílet"))
    }
```

18. **Testování animace sněžení**: Ujistěte se, že animace Lottie funguje, a přidejte tlačítko pro pauzu a obnovení animace.
- [ ] Kontrola

19. **Testování kreslení stromečku**: Zkontrolujte funkci, která vykresluje stromeček, a upravte logiku tak, aby byl kmen vždy vycentrován.
- [ ] Kontrola

20. **Testování navigace**: Ověřte správné přepínání fragmentů pomocí `BottomNavigationView` a přidání funkcí v každém fragmentu.
- [ ] kontrola (NUTNÉ SPUSTIT EMULÁTOR)