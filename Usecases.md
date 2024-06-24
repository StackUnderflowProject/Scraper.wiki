### PLTScraper

#### getTeamMap(season: Int): Map<String, String>

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season year for which team data is to be fetched.

##### Description:

This Kotlin function `getTeamMap` fetches team data (team names and their corresponding IDs) from the PrvaLiga website for a specified season. It uses web scraping techniques with the `skrape` library to extract data from the HTML structure of the webpage.

##### Steps:

1. **URL Construction**:

   - Constructs the URL (`teamsUrl`) based on the provided `season` to fetch team data from the PrvaLiga website.

2. **Web Scraping**:

   - Sends an HTTP request to the `teamsUrl` using `skrape`.
   - Parses the HTML response to extract team names and their corresponding IDs from table rows (`tr` elements) within the webpage's structure.

3. **Data Extraction**:

   - Iterates over each row (`tr`) in the table to extract relevant information.
   - Checks if the row contains a valid `onclick` attribute indicating a team ID.
   - If a valid ID is found using the specified pattern (`idPattern`), extracts the team name and ID and adds it to the `teamMap`.

4. **Return**:
   - Returns a `Map<String, String>` (`teamMap`) containing team names as keys and their corresponding IDs as values.

##### Example:

```kotlin
fun main() {
    // Fetch team map for the 2024 season
    val season = 2024
    val teamMap = getTeamMap(season)

    // Display fetched team names and IDs
    println("Fetched Team Map for Season $season:")
    teamMap.forEach { (name, id) ->
        println("Team Name: $name, ID: $id")
    }
}
```

<hr>

#### getTeams(teamMap: Map<String,String>, downloadLogo: Boolean): Teams

##### Function Overview:

- **Parameters:**
  - `teamMap`: A map of team names to their corresponding IDs on the website. If not provided, it defaults to the current year's teams.
  - `downloadLogo`: A boolean indicating whether to download the team's logo (`true`) or save the logo's URL (`false`).
- **Returns:**
  - A `Teams` object containing all the fetched teams.

##### Description:

This Kotlin function `getTeams` is responsible for fetching football team data from the PrvaLiga website. It utilizes the `skrape` library to scrape HTML content and extract team information, including details like team president, director, and coach. The function allows downloading team logos locally if specified.

##### Steps:

1. **Initialization**:

   - Sets up the base URL (`baseUrl`) for fetching team details.
   - Initializes an empty `Teams` object (`teams`) to store fetched team information.

2. **Fetching Team Data**:

   - Iterates over the provided `teamMap` (or defaults to current year's teams if not provided).
   - Constructs the team's URL using the `baseUrl` and team ID.
   - Scrapes the team's webpage using `skrape` to extract relevant details:
     - Fetches the team's logo URL.
     - Retrieves details like president, director, and coach from the webpage's HTML table.

3. **Handling Logo Download**:

   - If `downloadLogo` is `true`, downloads the team's logo image using `ImageUtil.downloadImage`.
   - Sets the logo path (`logoPath`) based on whether the logo was downloaded or the original URL.

4. **Creating `FootballTeam` Objects**:

   - Constructs a `FootballTeam` object for each team with the extracted details.
   - Adds the `FootballTeam` object to the `teams` list.

5. **Error Handling**:

   - Catches and logs any exceptions that occur during the scraping process.

6. **Return**:
   - Returns the populated `teams` object containing all the fetched team information.

##### Example Usage:

```kotlin
fun main() {
    // Fetch teams for the current year and download logos
    val currentYearTeams = getTeams(downloadLogo = true)

    // Display fetched team information
    println("Fetched Teams:")
    currentYearTeams.forEach { team ->
        println("Name: ${team.name}")
        println("President: ${team.president}")
        println("Director: ${team.director}")
        println("Coach: ${team.coach}")
        println("Logo Path: ${team.logoPath}")
        println()
    }
}
```

<hr>

#### getStandings(season: Int, teams: Teams): Standings

##### Function Overview:

- **Parameters:**

  - `season`: An integer representing the season year (defaults to the current year).
  - `teams`: A `Teams` object containing team information (defaults to the result of `getTeams()` function).

- **Returns:**
  - A `Standings` object containing all the fetched standings.

##### Steps:

1. **Initialization**:

   - Sets up the base URL for fetching standings data (`searchURL`).
   - Initializes an empty `Standings` object (`standings`) to store fetched standings.

2. **Fetching Standings Data**:

   - Uses the `skrape` library to send an HTTP request to the standings page (`searchURL`).
   - Parses the HTML response to extract standings data from the table rows (`tr` elements).

3. **Parsing Table Rows**:

   - Iterates over each row (`tr`) in the table.
   - Checks if the row contains 11 columns (indicating a valid standings entry).
   - Extracts specific data from the columns (such as place, team name, games played, wins, etc.) and converts them to appropriate data types.

4. **Mapping Team IDs**:

   - Attempts to map the extracted team name to its corresponding ID using the provided `teams` object.
   - Constructs a `DrawableStanding` object for each valid standings entry and adds it to the `standings` list.
   - Handles exceptions (e.g., team not found) by printing an error message.

5. **Return**:
   - Returns the `standings` object containing all the fetched standings data.

##### Example Usage:

```kotlin
fun main() {
    // Fetch teams for the current year
    val currentYearTeams = getTeams()

    // Fetch standings for the current season using fetched teams
    val currentSeasonStandings = getStandings(teams = currentYearTeams)

    // Display fetched standings
    println("Standings for the current season:")
    currentSeasonStandings.forEach { standing ->
        val teamName = currentYearTeams.find { it.id == standing.team }?.name ?: "Unknown"
        println("Place: ${standing.place}")
        println("Team: $teamName")
        println("Games Played: ${standing.gamesPlayed}")
        println("Wins: ${standing.wins}")
        println("Draws: ${standing.draws}")
        println("Losses: ${standing.losses}")
        println("Goals Scored: ${standing.goalsScored}")
        println("Goals Conceded: ${standing.goalsConceded}")
        println("Points: ${standing.points}")
        println()
    }
}
```

<hr>

#### getStadiums(teamMap: Map<String,String>, teams: Teams, downloadImage: Boolean): Stadiums

##### Function Overview:

- **Parameters:**
  - `teamMap`: A map of team names to their corresponding IDs on the website. If not provided, it defaults to the current year's teams.
  - `teams`: A `Teams` object containing all the teams. If not provided, it defaults to the result of the `getTeams()` function.
  - `downloadImage`: A boolean indicating whether to download the stadium's image (`true`) or save the image's URL (`false`).
- **Returns:**
  - A `Stadiums` object containing all the fetched stadiums.

##### Description:

This Kotlin function `getStadiums` retrieves stadium data from the PrvaLiga website. It utilizes the `skrape` library to scrape HTML content and extract stadium information, including details such as stadium name, build year, capacity, and location. The function allows downloading stadium images locally if specified.

##### Steps:

1. **Initialization**:

   - Sets up the base URL (`baseUrl`) and view URL (`viewUrl`) for fetching stadium details.
   - Initializes an empty `Stadiums` object (`stadiums`) to store fetched stadium information.

2. **Fetching Stadium Data**:

   - Iterates over the provided `teamMap` (or defaults to current year's teams if not provided).
   - Constructs the stadium's URL using the `baseUrl`, team ID, and `viewUrl`.
   - Scrapes the stadium's webpage using `skrape` to extract relevant details:
     - Fetches the stadium's image URL.
     - Retrieves stadium name, build year, capacity, and location from the webpage's HTML content.

3. **Handling Image Download**:

   - If `downloadImage` is `true`, downloads the stadium image using `ImageUtil.downloadImage`.
   - Sets the stadium image path (`imagePath`) based on whether the image was downloaded or the original URL.

4. **Creating `Stadium` Objects**:

   - Constructs a `Stadium` object for each stadium with the extracted details.
   - Adds the `Stadium` object to the `stadiums` list.

5. **Error Handling**:

   - Catches and logs any exceptions that occur during the scraping process.

6. **Return**:
   - Returns the populated `stadiums` object containing all the fetched stadium information.

##### Example Usage:

```kotlin
fun main() {
    // Fetch stadiums for the current year's teams and download stadium images
    val currentYearStadiums = getStadiums()
    val currentYearTeams = getTeams()

    // Display fetched stadium information
    println("Fetched Stadiums:")
    currentYearStadiums.forEach { stadium ->
        val teamName = currentYearTeams.find { it.id == stadium.teamId }?.name ?: "Unknown"
        println("Stadium Name: ${stadium.name}")
        println("Team: $teamName")
        println("Build Year: ${stadium.buildYear}")
        println("Capacity: ${stadium.capacity}")
        println("Location: ${stadium.location}")
        println("Image Path: ${stadium.imagePath}")
        println()
    }
}
```

<hr>

#### getMatches(season: Int, teams: Teams, stadiums: Stadiums): Matches

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season year. If not provided, it defaults to the current year.
  - `teams`: A `Teams` object containing all the teams. If not provided, it defaults to the result of the `getTeams()` function.
  - `stadiums`: A `Stadiums` object containing all the stadiums. If not provided, it defaults to the result of the `getStadiums()` function.
- **Returns:**
  - A `Matches` object containing all the fetched matches.

##### Description:

This Kotlin function `getMatches` fetches match data from the PrvaLiga website for a specified season. It uses the `skrape` library to scrape HTML content and extract match information from the corresponding webpage. The function requires `Teams` and `Stadiums` objects to map team and stadium IDs to the extracted match data.

##### Steps:

1. **Initialization**:

   - Constructs the URL (`teamsUrl`) to fetch match data based on the specified season.

2. **Fetching Match Data**:

   - Sends an HTTP request to the match page (`teamsUrl`) using `skrape`.
   - Parses the HTML response to extract match details from table rows (`tr` elements) with the class `klub_all`.

3. **Parsing Table Rows**:

   - Iterates over each row (`tr.klub_all`) in the table.
   - Extracts specific match data (such as team names, date, location, score, etc.) from the columns (`td` elements) of each row.

4. **Mapping Team and Stadium IDs**:

   - Finds the corresponding team IDs (`home` and `away`) and stadium ID (`stadium`) based on the extracted team names and locations.
   - Handles exceptions if a team or stadium is not found.

5. **Creating `Match` Objects**:

   - Constructs a `Match` object for each match with the extracted details.
   - Adds the `Match` object to the `matches` list in the `Matches` object.

6. **Return**:
   - Returns the populated `matches` object containing all the fetched match data.

##### Example Usage:

```kotlin
fun main() {
    // Fetch matches for the current season, teams, and stadiums
    val currentSeasonTeams = getTeams()
    val currentSeasonStadiums = getStadiums(currentSeasonTeams)
    val currentSeasonMatches = getMatches(
      teams = currentSeasonTeams,
      stadiums = currentSeasonStadiums
    )

    // Display fetched match information
    println("Fetched Matches:")
    currentSeasonMatches.forEach { match ->
        val homeTeam = currentSeasonTeams.find { it.id == match.home }?.name ?: "Unknown"
        val awayTeam = currentSeasonTeams.find { it.id == match.away }?.name ?: "Unknown"
        val stadiumName = currentSeasonStadiums.find { it.id == match.stadium }?.name ?: "Unknown"
        println("Date: ${match.date}")
        println("Location: ${match.location}")
        println("Stadium: $stadiumName")
        println("Home Team: $homeTeam")
        println("Away Team: $awayTeam")
        if (match.played) {
            println("Score: ${match.score}")
        } else {
            println("Time: ${match.time}")
        }
        println()
    }
}
```

<hr>

#### saveAllData(season: Int, fileType: FileType):

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season year. If not provided, it defaults to the current year.
  - `fileType`: A `FileType` enum value indicating the format in which to save the data (default: JSON).

##### Description:

This Kotlin function `saveAllData` automates the process of fetching and saving comprehensive sports data (teams, stadiums, standings, matches) for a specified season from the PrvaLiga website. The fetched data is then saved into files in a specified format (CSV, XML, or JSON) based on the provided `fileType`.

##### Steps:

1. **Fetching Team Map**:

   - Retrieves a map of team names to their corresponding IDs on the website for the specified `season`.

2. **Fetching Team Data**:

   - Fetches detailed team information using the fetched `teamMap`.

3. **Fetching Stadium Data**:

   - Fetches stadium data based on the `teamMap` and fetched `teams`.

4. **Fetching Standings Data**:

   - Retrieves standings data for the specified `season` using the fetched `teams`.

5. **Fetching Match Data**:

   - Fetches match data for the specified `season` using the fetched `teams` and `stadiums`.

6. **Saving Data**:
   - Depending on the specified `fileType` (CSV, XML, JSON), saves the fetched data (teams, matches, stadiums, standings) into respective files.

##### Example Usage:

```kotlin
fun main() {
    // Save all data for the 2024 season in JSON format
    saveAllData(2024, FileType.JSON)

    println("Data saved successfully!")
}
```

<hr>

### RZSScraper

#### getTeams(season: Int): Teams

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which team data is to be fetched. Defaults to the current year.

##### Description:

This Kotlin function `getTeams` fetches handball team data from the RZS (Rokometna Zveza Slovenije) website for a specified season. It uses Selenium WebDriver with ChromeDriver to interact with the webpage and extract team information from the table of teams.

##### Steps:

1. **URL Construction**:

   - Constructs the search URL (`searchUrl`) based on the provided `season` to fetch team data from the RZS website.

2. **Web Scraping with Selenium**:

   - Initializes a headless ChromeDriver using Selenium for automated browsing.
   - Navigates to the `searchUrl` to load the webpage.

3. **Data Extraction**:

   - Uses Selenium to locate and extract elements (team logo, team name, coach, etc.) from the webpage's table (`tbody`).
   - Iterates over each row (`tr`) in the table to extract relevant team information.
   - Retrieves the team logo URL, team name, and coach details for each team and constructs a `HandballTeam` object.
   - Adds each `HandballTeam` object to the `Teams` collection.

4. **Cleanup**:

   - Ensures proper cleanup by quitting the ChromeDriver after data extraction is completed.

5. **Return**:
   - Returns a `Teams` object containing all the fetched handball teams for the specified season.

##### Example:

```kotlin
fun main() {
    // Fetch handball teams for the 2024 season
    val season = 2024
    val fetchedTeams = getTeams(season)

    // Display fetched team information
    println("Fetched Handball Teams for Season $season:")
    fetchedTeams.forEach { team ->
        println("Team Name: ${team.name}")
        println("Coach: ${team.coach}")
        println("Logo URL: ${team.logoPath}")
        println()
    }
}
```

<hr>

#### getStandings(season: Int, teams: Teams): Standings

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which standings are to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.

##### Description:

This Kotlin function `getStandings` fetches handball standings from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract standings data from the standings table.

##### Steps:

1. **URL Construction**:

   - Constructs the standings URL (`standingsUrl`) based on the provided `season` to fetch standings data from the RZS website.

2. **Web Scraping with Selenium**:

   - Initializes a headless ChromeDriver using Selenium for automated browsing.
   - Navigates to the `standingsUrl` to load the webpage.

3. **Data Extraction**:

   - Uses Selenium to locate and extract elements (standing position, team name, games played, wins, draws, losses, goals scored, goals conceded, points) from the webpage's standings table (`tbody`).
   - Iterates over each row (`tr`) in the standings table to extract relevant standings information for each team.
   - Constructs a `DrawableStanding` object for each team based on the extracted data and adds it to the `Standings` collection.

4. **Cleanup**:

   - Ensures proper cleanup by quitting the ChromeDriver after data extraction is completed.

5. **Return**:
   - Returns a `Standings` object containing all the fetched handball standings for the specified season.

##### Example:

```kotlin
fun main() {
    // Fetch handball standings for the 2024 season
    val season = 2024
    val teams = getTeams(season) // Fetch teams for the specified season
    val fetchedStandings = getStandings(season, teams)

    // Display fetched standings information
    println("Fetched Handball Standings for Season $season:")
    fetchedStandings.forEach { standing ->
        val teamName = teams.find { it.id == standing.team }?.name ?: "Unknown Team"
        println("Place: ${standing.place}")
        println("Team: $teamName")
        println("Games Played: ${standing.gamesPlayed}")
        println("Wins: ${standing.wins}")
        println("Draws: ${standing.draws}")
        println("Losses: ${standing.losses}")
        println("Goals Scored: ${standing.goalsScored}")
        println("Goals Conceded: ${standing.goalsConceded}")
        println("Points: ${standing.points}")
        println()
    }
}
```

<hr>

#### getArenas(season: Int, teams: Teams): Stadiums

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which arenas are to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.

##### Description:

This Kotlin function `getArenas` fetches handball arenas from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract arena data from the teams table.

##### Steps:

1. **URL Construction**:

   - Constructs the arenas URL (`arenasUrl`) based on the provided `season` to fetch arena data from the RZS website.

2. **Web Scraping with Selenium**:

   - Initializes a headless ChromeDriver using Selenium for automated browsing.
   - Navigates to the `arenasUrl` to load the webpage.

3. **Data Extraction**:

   - Uses Selenium to locate and extract elements (team name, team address, arena name) from the webpage's teams table (`tbody`).
   - Iterates over each row (`tr`) in the teams table to extract relevant arena information for each team.
   - Constructs a `Stadium` object for each arena based on the extracted data and adds it to the `Stadiums` collection.

4. **Cleanup**:

   - Ensures proper cleanup by quitting the ChromeDriver after data extraction is completed.

5. **Return**:
   - Returns a `Stadiums` object containing all the fetched handball arenas for the specified season.

##### Example:

```kotlin
fun main() {
    // Fetch handball arenas for the 2024 season
    val season = 2024
    val teams = getTeams(season) // Fetch teams for the specified season
    val fetchedArenas = getArenas(season, teams)

    // Display fetched arenas information
    println("Fetched Handball Arenas for Season $season:")
    fetchedArenas.forEach { arena ->
        val teamName = teams.find { it.id == arena.teamId }?.name ?: "Unknown Team"
        println("Arena: ${arena.name}")
        println("Team: $teamName")
        println("Location: ${arena.location}")
        println()
    }
}
```

<hr>

#### getMatches(season: Int, teams: Teams, arenas: Stadiums): Matches

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which match data is to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.
  - `arenas`: A `Stadiums` object containing all the arenas for the specified season. Defaults to the result of the `getArenas()` function.

##### Description:

This Kotlin function `getMatches` fetches handball match data from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract match data from the schedule table.

##### Steps:

1. **URL Construction**:

   - Constructs the matches URL (`matchesUrl`) based on the provided `season` to fetch match data from the RZS website.

2. **Web Scraping with Selenium**:

   - Initializes a headless ChromeDriver using Selenium for automated browsing.
   - Navigates to the `matchesUrl` to load the webpage.

3. **Data Extraction**:

   - Uses Selenium to locate and extract elements (match details: home team, away team, date, arena, score) from the webpage's match schedule table.
   - Iterates over each match element to extract relevant match information.
   - Constructs a `Match` object for each match based on the extracted data and adds it to the `Matches` collection.

4. **Cleanup**:

   - Ensures proper cleanup by quitting the ChromeDriver after data extraction is completed.

5. **Return**:
   - Returns a `Matches` object containing all the fetched handball match data for the specified season.

##### Example:

```kotlin
fun main() {
    // Fetch handball matches for the 2024 season
    val season = 2024
    val teams = getTeams(season) // Fetch teams for the specified season
    val arenas = getArenas(season, teams) // Fetch arenas for the specified season
    val fetchedMatches = getMatches(season, teams, arenas)

    // Display fetched match information
    println("Fetched Handball Matches for Season $season:")
    fetchedMatches.forEach { match ->
        val homeTeamName = teams.find { it.id == match.home }?.name ?: "Unknown Team"
        val awayTeamName = teams.find { it.id == match.away }?.name ?: "Unknown Team"
        println("Home Team: $homeTeamName")
        println("Away Team: $awayTeamName")
        println("Date: ${match.date}")
        println("Location: ${match.location}")
        println("Score: ${match.score}")
        println("Played: ${match.played}")
        println()
    }
}
```

<hr>

#### saveAllData(season: Int, fileType: FileType)

##### Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which data is to be fetched. Defaults to the current year.
  - `fileType`: A `FileType` enum value indicating the file format in which to save the fetched data. Defaults to JSON.

##### Description:

This Kotlin function `saveAllData` automates the retrieval and storage of handball-related data (teams, arenas, standings, matches) for a specified season from the RZS (Rokometna Zveza Slovenije) website. The fetched data is then saved in the specified file format (JSON, XML, or CSV).

##### Steps:

1. **Team Retrieval**:

   - Calls `getTeams` to fetch all handball teams for the specified `season`.

2. **Arena Retrieval**:

   - Calls `getArenas` to fetch all arenas associated with the fetched teams for the specified `season`.

3. **Standings Retrieval**:

   - Calls `getStandings` to fetch the standings for the specified `season` based on the fetched teams.

4. **Match Retrieval**:

   - Calls `getMatches` to fetch all handball matches for the specified `season` based on the fetched teams and arenas.

5. **Data Saving**:
   - Based on the specified `fileType`, saves the fetched data (teams, arenas, standings, matches) into corresponding files (JSON, XML, or CSV).

##### Example:

```kotlin
fun main() {
    val season = 2024 // Specify the season for which data is to be fetched
    val fileType = FileType.JSON // Specify the file format for saving the fetched data

    // Fetch and save all handball-related data for the specified season
    saveAllData(season, fileType)

    println("Data for Season $season has been fetched and saved in $fileType format.")
}
```

<hr>

### KZSScraper

#### getTeamUrlMap(): Map<Stirng, String>

##### Function Overview:

- **Description:**
  This Kotlin function `getTeamUrlMap` fetches a map of basketball team names to their corresponding URLs from the Eurobasket website.

- **Return Type:**
  `Map<String, String>`: A map where keys are team names and values are the URLs corresponding to each team.

##### Description:

The `getTeamUrlMap` function is designed to extract basketball team names along with their URLs from the Eurobasket website's Slovenian basketball league page.

##### Steps:

1. **Request Setup**:

   - Sets up an HTTP request to the Eurobasket page containing the list of basketball teams.

2. **Data Extraction**:

   - Parses the HTML response and extracts specific elements (`div.BasketBallTeamDetailsLine`) that represent individual basketball team entries.

3. **Iterative Processing**:

   - Iterates over each team entry and retrieves the team name (`div.BasketBallTeamName`) and its corresponding URL (`div.BasketBallTeamName > a`).

4. **Map Creation**:

   - Constructs a map (`getTeamUrlMap`) where each team name is mapped to its respective URL.

5. **Return**:
   - Returns the populated `teamUrlMap` containing basketball team names as keys and their URLs as values.

##### Example:

```kotlin
fun main() {
    // Fetch the map of team names to their Eurobasket URLs
    val teamUrlMap = getTeamMapUrl()

    // Print the extracted team URLs
    println("Basketball Team URLs:")
    teamUrlMap.forEach { (teamName, url) ->
        println("$teamName: $url")
    }
}
```

<hr>

#### getTeams(teamUrlMap: Map<String, String>): Teams

##### Function Overview:

- **Description:**
  This Kotlin function `getTeams` fetches basketball team data (names, logos) from the Eurobasket website for the Slovenian basketball league.

- **Parameters:**

  - `teamUrlMap` (Optional): A map of basketball team names to their corresponding URLs on the Eurobasket website.

- **Return Type:**
  `Teams`: An object containing all the fetched basketball teams.

##### Description:

The `getTeams` function is responsible for retrieving basketball team data (names and logos) from the specified Eurobasket webpage. It leverages web scraping techniques to extract relevant information and populate a `Teams` object.

##### Steps:

1. **Input Validation**:

   - Checks if a `teamUrlMap` is provided. If not, it fetches the map using the `getTeamUrlMap` function.

2. **HTTP Request**:

   - Sends an HTTP request to the Eurobasket webpage containing basketball team details.

3. **Data Extraction**:

   - Parses the HTML response and extracts elements (`div.BasketBallTeamDetailsLine`) representing individual basketball team entries.

4. **Iterative Processing**:

   - Iterates over each team entry and retrieves the team's name (`div.BasketBallTeamName`) and logo URL (`img` tag's `src` attribute).
   - Creates `BasketballTeam` objects using the extracted data and adds them to the `Teams` collection.

5. **Logging**:

   - Logs the number of teams fetched.

6. **Coaches Data Fetching**:

   - Calls the `getCoaches` function to retrieve and assign coach information to the fetched teams using the provided `teamUrlMap`.

7. **Return**:
   - Returns the populated `Teams` object containing all the fetched basketball teams.

##### Example:

```kotlin
fun main() {
    // Fetch the basketball teams from the Eurobasket website
    val teams = getTeams()

    // Display the fetched teams
    println("Fetched Basketball Teams:")
    teams.forEachIndexed { index, team ->
        println("${index + 1}. ${team.name} - Coach: ${team.coach}")
    }
}
```

<hr>

#### getArenas(teams: Teams, teamUrlMap: Map<String, String>): Stadiums

##### Function Overview:

- **Description:**
  This Kotlin function `getArenas` fetches arena data (names, capacities, images, locations) associated with basketball teams from the Eurobasket website.

- **Parameters:**

  - `teams` (Optional): A `Teams` object containing basketball team data. If not provided, it defaults to the teams fetched by `getTeams`.
  - `teamUrlMap` (Optional): A map of basketball team names to their corresponding URLs on the Eurobasket website. If not provided, it defaults to the URLs fetched by `getTeamUrlMap`.

- **Return Type:**
  `Stadiums`: An object containing all the fetched arena data.

##### Description:

The `getArenas` function is responsible for retrieving arena information (names, capacities, images, locations) associated with basketball teams from Eurobasket webpages. It uses web scraping techniques to extract relevant details and populate a `Stadiums` object.

##### Steps:

1. **Input Validation**:

   - Checks if `teams` and `teamUrlMap` are provided. If not, fetches them using `getTeams` and `getTeamUrlMap` respectively.

2. **HTTP Requests & Data Extraction**:

   - Iterates over each team's URL in the `teamUrlMap`.
   - Sends HTTP requests to retrieve webpage content for each team.
   - Parses the HTML response to extract arena-related details such as stadium name, capacity, image path, and address.
   - Uses regex (`arenaPattern`) to extract arena-specific data from the webpage.

3. **Populating Stadiums Object**:

   - Creates `Stadium` objects using the extracted data and adds them to the `Stadiums` collection.
   - Assigns the team ID to each stadium based on matching team names.

4. **Error Handling & Logging**:

   - Handles exceptions gracefully and logs relevant messages during the data retrieval process.

5. **Return**:
   - Returns the populated `Stadiums` object containing all the fetched arena data associated with basketball teams.

##### Example:

```kotlin
fun main() {
    // Fetch the basketball teams and their arenas from the Eurobasket website
    val teams = getTeams()
    val arenas = getArenas(teams)

    // Display the fetched arenas
    println("Fetched Arenas:")
    arenas.forEachIndexed { index, arena ->
        println("${index + 1}. ${arena.name} - Capacity: ${arena.capacity}, Location: ${arena.location}")
    }
}
```

<hr>

#### getStandings(teams): Standings

##### Function Overview:

- **Description:**
  This Kotlin function `getStandings` retrieves basketball team standings from the Eurobasket website.

- **Parameters:**

  - `teams` (Optional): A `Teams` object containing basketball team data. If not provided, it defaults to the teams fetched by `getTeams`.

- **Return Type:**
  `Standings`: An object containing all the fetched standings data.

##### Description:

The `getStandings` function is responsible for fetching basketball team standings from the Eurobasket webpage and populating a `Standings` object with the retrieved data.

##### Steps:

1. **HTTP Requests & Data Extraction**:

   - Sends an HTTP request to retrieve the webpage content containing team standings.
   - Parses the HTML response to extract team standings data such as team name, place, games played, wins, losses, goals scored, and goals conceded.

2. **Populating Standings Object**:

   - Creates `BasketballStanding` objects using the extracted data and adds them to the `Standings` collection.
   - Matches the team names to their corresponding IDs from the provided `Teams` object.

3. **Error Handling & Logging**:

   - Handles exceptions gracefully and logs relevant messages during the data retrieval process.

4. **Return**:
   - Returns the populated `Standings` object containing all the fetched standings data.

##### Example:

```kotlin
fun main() {
    // Fetch the basketball team standings from the Eurobasket website
    val teams = getTeams()
    val standings = getStandings(teams = teams)

    // Display the fetched standings
    println("Fetched Standings:")
    standings.forEachIndexed { index, standing ->
        val teamName = teams.find { it.id == standing.team }?.name ?: "Unknown"
        println("${index + 1}. $teamName - Place: ${standing.place}, Wins: ${standing.wins}, Losses: ${standing.losses}")
    }
}
```

<hr>

#### getMatches(teams: Teams, arenas: Stadiums): Matches

##### Function Overview:

- **Description:**
  This Kotlin function `getMatches` retrieves basketball match data from the Eurobasket website.

- **Parameters:**

  - `teams` (Optional): A `Teams` object containing basketball team data. If not provided, it defaults to the teams fetched by `getTeams`.
  - `arenas` (Optional): A `Stadiums` object containing arena data. If not provided, it defaults to the arenas fetched by `getArenas`.

- **Return Type:**
  `Matches`: An object containing all the fetched match data.

##### Description:

The `getMatches` function is responsible for fetching basketball match data from the Eurobasket webpage and populating a `Matches` object with the retrieved data.

##### Steps:

1. **Data Preparation**:

   - Sets up necessary data structures such as `dateMap` to handle date parsing.
   - Initializes date formatters and regex patterns for parsing dates and match details.

2. **HTTP Requests & Data Extraction**:

   - Sends an HTTP request to retrieve the webpage content containing basketball match data.
   - Parses the HTML response to extract match data such as match date, home team, away team, result, etc.

3. **Populating Matches Object**:

   - Creates `Match` objects using the extracted data and adds them to the `Matches` collection.
   - Matches team and arena names to their corresponding IDs from the provided `Teams` and `Stadiums` objects.

4. **Error Handling & Logging**:

   - Handles exceptions gracefully and logs relevant messages during the data retrieval process.

5. **Return**:
   - Returns the populated `Matches` object containing all the fetched match data.

##### Example:

```kotlin
fun main() {
    // Fetch the basketball matches from the Eurobasket website
    val teams = getTeams()
    val matches = getMatches(teams = teams)

    // Display the fetched matches
    println("Fetched Matches:")
    matches.forEachIndexed { index, match ->
        val homeTeam = teams.find { it.id == match.home }?.name ?: "Unknown"
        val awayTeam = teams.find { it.id == match.away }?.name ?: "Unknown"
        println("${index + 1}. ${homeTeam} vs ${awayTeam} - Date: ${match.date}, Result: ${match.score}")
    }
}
```

<hr>

#### saveAllData(fileType: FileType)

##### Function Overview:

- **Description:**
  This Kotlin function `saveAllData` fetches various basketball-related data from the Eurobasket website and saves it in a specified file format.

- **Parameters:**

  - `fileType` (Optional): A `FileType` enum indicating the format in which to save the data. Defaults to JSON.

- **Return Type:**
  `Unit`: The function does not return a value; it saves data to files.

##### Description:

The `saveAllData` function is responsible for fetching and saving all relevant basketball data (teams, coaches, arenas, standings, and matches) from the Eurobasket website into files of a specified format.

##### Steps:

1. **Fetching Data**:

   - Retrieves a map of team names to their corresponding URLs using `getTeamUrlMap`.
   - Fetches basketball teams, arenas, standings, and matches using helper functions (`getTeams`, `getArenas`, `getStandings`, `getMatches`).

2. **Saving Data**:

   - Depending on the specified `fileType` (JSON, XML, CSV), saves each type of data (teams, standings, arenas, matches) to corresponding files.

3. **Error Handling**:
   - Handles any exceptions that might occur during data fetching or saving.

##### Example:

```kotlin
fun main() {
    // Save all basketball-related data from Eurobasket to JSON files
    saveAllData(FileType.JSON)

    println("Data saved successfully!")
}
```