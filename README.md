# RecuperacionAndroidfull

**Español** | [English](#english)

Aplicación Android en Kotlin con una agenda de contactos: una lista (`ListFragment`, `RecyclerView` con `ContactoAdapter`) y una pantalla de detalle (`DetailFragment`) con navegación entre fragmentos mediante Navigation y Safe Args. Los datos de los cinco contactos (ficticios) están en `strings.xml` y se cargan desde `Datasource`. El menú abre una página web con un `Intent`.

Es la base del examen de recuperación de Programación Multimedia y de Dispositivos Móviles (diciembre de 2022), entregada por el profesor. La conservo como referencia de estudio y no le pongo licencia.

## Datos técnicos

- `compileSdk` 32, `minSdk` 21, Kotlin, View Binding / Data Binding.
- Navigation con Safe Args, `RecyclerView`.
- Los emails de los contactos de ejemplo usan `example.com`.

## Estado

No he podido compilarla ni ejecutarla en este entorno (no hay Android SDK). Para probarla, abre la carpeta en Android Studio y ejecuta el módulo `app`.

---

## English

Kotlin Android app with a contact book: a list screen (`ListFragment`, a `RecyclerView` with `ContactoAdapter`) and a detail screen (`DetailFragment`), connected through Navigation with Safe Args. The five (fictional) contacts live in `strings.xml` and are loaded by `Datasource`. The menu opens a web page through an `Intent`.

It is the base project for the Mobile Development resit exam (December 2022), handed out by the teacher. I keep it as a study reference and it carries no license.

Technical notes: `compileSdk` 32, `minSdk` 21, Kotlin, Navigation + Safe Args, `RecyclerView`. Sample contact emails use `example.com`.

Status: not built or run here (no Android SDK available). Open the folder in Android Studio and run the `app` module.
