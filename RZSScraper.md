RZSScraper

# getTeams(season: Int): Teams

## Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which team data is to be fetched. Defaults to the current year.

## Description:

This Kotlin function `getTeams` fetches handball team data from the RZS (Rokometna Zveza Slovenije) website for a specified season. It uses Selenium WebDriver with ChromeDriver to interact with the webpage and extract team information from the table of teams.

## Steps:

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

## Example:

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

# getStandings(season: Int, teams: Teams): Standings

## Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which standings are to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.

## Description:

This Kotlin function `getStandings` fetches handball standings from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract standings data from the standings table.

## Steps:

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

## Example:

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

# getArenas(season: Int, teams: Teams): Stadiums

## Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which arenas are to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.

## Description:

This Kotlin function `getArenas` fetches handball arenas from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract arena data from the teams table.

## Steps:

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

## Example:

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

# getMatches(season: Int, teams: Teams, arenas: Stadiums): Matches

## Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which match data is to be fetched. Defaults to the current year.
  - `teams`: A `Teams` object containing all the teams for the specified season. Defaults to the result of the `getTeams()` function.
  - `arenas`: A `Stadiums` object containing all the arenas for the specified season. Defaults to the result of the `getArenas()` function.

## Description:

This Kotlin function `getMatches` fetches handball match data from the RZS (Rokometna Zveza Slovenije) website for a specified season. It utilizes Selenium WebDriver with ChromeDriver to interact with the webpage and extract match data from the schedule table.

## Steps:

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

## Example:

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

# saveAllData(season: Int, fileType: FileType)

## Function Overview:

- **Parameters:**
  - `season`: An integer representing the season for which data is to be fetched. Defaults to the current year.
  - `fileType`: A `FileType` enum value indicating the file format in which to save the fetched data. Defaults to JSON.

## Description:

This Kotlin function `saveAllData` automates the retrieval and storage of handball-related data (teams, arenas, standings, matches) for a specified season from the RZS (Rokometna Zveza Slovenije) website. The fetched data is then saved in the specified file format (JSON, XML, or CSV).

## Steps:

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

## Example:

```kotlin
fun main() {
    val season = 2024 // Specify the season for which data is to be fetched
    val fileType = FileType.JSON // Specify the file format for saving the fetched data

    // Fetch and save all handball-related data for the specified season
    saveAllData(season, fileType)

    println("Data for Season $season has been fetched and saved in $fileType format.")
}
```