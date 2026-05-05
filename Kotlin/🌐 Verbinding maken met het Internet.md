Om data van het internet te halen in een Android-app, maken we gebruik van **RESTful services** en bibliotheken zoals **Retrofit**.

---
## 🏛️ RESTful Services

REST (Representational State Transfer) is de standaard voor webcommunicatie.

- **Uniforme Interface**: Maakt gebruik van standaard HTTP-methoden:
    
    - `GET`: Gegevens ophalen.
        
    - `POST`: Nieuwe gegevens aanmaken.
        
    - `PUT`: Bestaande gegevens bijwerken.
        
    - `DELETE`: Gegevens verwijderen.
        
- **URI (Uniform Resource Identifier)**: Elke bron (resource) heeft een uniek adres.

```kotlin
interface TaskApiService {
    // GET: Haal een lijst van alle taken op van de server
    @GET("tasks")
    suspend fun getAllTasks(): List<Task>

    // POST: Maak een gloednieuwe taak aan op de server
    @POST("tasks")
    suspend fun createTask(@Body task: Task): Task

    // PUT: Werk een bestaande taak volledig bij (bijv. naam veranderen)
    @PUT("tasks/{id}")
    suspend fun updateTask(@Path("id") id: Int, @Body task: Task): Task

    // DELETE: Verwijder een specifieke taak van de server
    @DELETE("tasks/{id}")
    suspend fun deleteTask(@Path("id") id: Int)
}
```
> 	
> **Het verschil tussen PUT en POST**: Gebruik **POST** om iets nieuws te creëren en **PUT** om iets dat al bestaat te updaten.
---

## ⚡ Asynchroon Android (Coroutines)

Netwerkverzoeken mogen de "Main Thread" (UI) nooit blokkeren. Hiervoor gebruiken we **Coroutines**.

### Belangrijke Begrippen:

- **Suspend functies**: Functies die hun uitvoering kunnen pauzeren zonder de thread te blokkeren (bijv. `delay(1000)`).
    
- **Coroutine Scopes**: Bepalen de levensduur van een coroutine (bijv. `viewModelScope`).
	```kotlin
	/*
	Deze functie pauzeert de uitvoering zonder de telefoon te laten crashen
	*/
	suspend fun fetchTaskFromServer(): String {
		delay(2000) // Simuleer een netwerkverzoek van 2 seconden
		return "Taak: Afwas doen"
	}
	```
    
- **Dispatchers**: Bepalen op welke thread de code draait:
    
    - `Dispatchers.Main`: Voor UI-updates.
        
    - `Dispatchers.IO`: Geoptimaliseerd voor netwerk- en schijfactiviteiten.
	```kotlin
		class TaskViewModel : ViewModel() {
		
			fun loadData() {
				// viewModelScope: Als de gebruiker het scherm verlaat, 
				// stopt dit proces automatisch
				viewModelScope.launch {
					
					/*
					Dispatchers.IO: 
					Verplaats het zware werk naar de achtergrond (netwerk) 
					*/
					val result = withContext(Dispatchers.IO) {
						MarsApi.retrofitService.getPhotos() // API call
					}
					
					// Terug in de Main thread: Update de UI met het resultaat
					updateUI(result)
				}
			}
	}
	```
---

## 🚀 Retrofit

Retrofit is een type-safe REST-client voor Java en Android die HTTP-verzoeken omzet naar Kotlin-interfaces.

Retrofit bestaat uit drie hoofdonderdelen:

### 1. Data Class

De Kotlin-representatie van het JSON-antwoord.

```kotlin
@Serializable
data class MarsPhoto(
    val id: String,
    @SerialName(value = "img_src") val imgSrc: String
)
```

### 2. Interface

Hier definieer je de HTTP-operaties en de eindpunten.

Kotlin

```kotlin
interface MarsApiService {
    @GET("photos")
    suspend fun getPhotos(): List<MarsPhoto>
}
```

### 3. Retrofit Builder object

Dit object configureert de basis-URL en de converter (bijv. voor JSON naar Kotlin).

```kotlin
private const val BASE_URL = "https://android-kotlin-fun-mars-server.appspot.com"

private val retrofit = Retrofit.Builder()
    .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
    .baseUrl(BASE_URL)
    .build()

object MarsApi {
    val retrofitService: MarsApiService by lazy {
        retrofit.create(MarsApiService::class.java)
    }
}
```

---

## 🖼️ Afbeeldingen laden met Glide

Voor het efficiënt laden van afbeeldingen vanaf een URL in je app wordt vaak **Glide** gebruikt.

Kotlin

```Kotlin
Glide.with(context)
    .load(imgUri)
    .into(imageView)
```

Stappenplan voor je eerste app:

1. **API opzetten**: Zorg dat je een eindpunt hebt.
    
2. **Retrofit toevoegen**: Definieer je data classes en interface.
    
3. **State bijhouden**: Volg de status van het API-verzoek (Loading, Success, Error).
    
4. **Data tonen**: Geef de opgehaalde gegevens weer in je UI.