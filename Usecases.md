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