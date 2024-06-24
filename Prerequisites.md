### Tools

- Kotlin JDK version 21
- Kotlin JVM verson 1.9.23
- IDE for Kotlin (InteliJ IDEA)

### Dependencies

- [Skrape{it} Skrapeit » 1.1.5](https://mvnrepository.com/artifact/it.skrape/skrapeit/1.1.5)
  - A Kotlin-based testing/scraping/parsing library providing the ability to analyze and extract data from HTML (server & client-side rendered).
  - It places particular emphasis on ease of use and a high level of readability by providing an intuitive DSL.
  - First and foremost it aims to be a testing lib, but it can also be used to scrape websites in a convenient fashion.
- [Skrape{it} HTTP Fetcher » 1.1.5](https://mvnrepository.com/artifact/it.skrape/skrapeit-http-fetcher/1.1.5)
  - Used in combination with Skrape{it} to fetch and scrape SSR web pages.
- [Selenium Java » 4.20.0](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java/4.20.0)
  - Selenium provides support for the automation of web browsers.
  - It provides extensions to emulate user interaction with browsers, a distribution server for scaling browser allocation, and the infrastructure for implementations of the W3C WebDriver specification.
  - Used to fetch and scrape dynamic web pages.
- [MongoDB Driver » 5.1.0](https://mvnrepository.com/artifact/org.mongodb/mongodb-driver-sync/5.1.0)
  - The MongoDB Synchronous Driver
  - Used for ObjectId implementation
- [Gson » 2.10.1](https://mvnrepository.com/artifact/com.google.code.gson/gson/2.10.1)
  - Gson is a Java library that can be used to convert Java Objects into their JSON representation.
  - It can also be used to convert a JSON string to an equivalent Java object.
- [Google geocoding API](https://developers.google.com/maps/documentation/geocoding/overview)

  - Used to transform address to coordinates
  - Requires own api key