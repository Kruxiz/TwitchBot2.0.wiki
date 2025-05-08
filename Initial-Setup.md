# Connecting to Spotify
What are we doing - creating a "test" app for ourselves that we use to connect to Spotify API.

Why can't we use some pre-created app and just connect through it? Because it will require the app author to maintain the whole backend (AKA servers) infrastructure which usually costs money and can potentially leak sensitive information.

There's a "Client Secret" value that is hidden by default and it should be treated as a password. We are going to save everything that is required to the Environment Variables. It's a relatively easy but safe way to store private information like secrets, passwords or tokens.

* Go to Spotify for Developers https://developer.spotify.com/dashboard/, Login and accept the terms of the agreement (this app fully complies with the agreement, but be sure to double check the papers before you accept it).

* Click "CREATE AN APP"

![](https://private-user-images.githubusercontent.com/2943071/322490311-29545029-4566-433d-9191-6d9adf349321.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5MDMxMS0yOTU0NTAyOS00NTY2LTQzM2QtOTE5MS02ZDlhZGYzNDkzMjEucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTI4Y2FhMDZiMWEzYTgwZDdmMzc1MTY1MDA0NTdjYzBjNDAyYTNiMTY2NDk5Mzg1MGNhMzdjNDNlMTMyNGUyZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.9I1spvrk7mapM2KmrgDkNf5Tvc2Inc9WqoyjR3rBBwE)

* Type any name and description
* For redirect URI type http://localhost:8888/callback
* Check "Web API" option
* Double-check the Terms of Service and accept if you do
* Click "Save" button

![](https://private-user-images.githubusercontent.com/2943071/322491422-683c786e-5321-48bb-b0ce-bf9716cf94b5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5MTQyMi02ODNjNzg2ZS01MzIxLTQ4YmItYjBjZS1iZjk3MTZjZjk0YjUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NmJkYmQwZGU2Njk2ZjgxOWNhYTcwZWQyZmJhNzQwNTc5N2ZjYzhiMTY1YTg0MWJlY2U1ODZlYTUyZGU1ZmNjNyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.fHcPLCvsml127GBVREcsGDm_FX8nvnZ_1YYy_lOLU4I)

* You will be redirected to the APP page. Click "Settings" at the top-right corner. You will need two things from that page, so keep it open for now
![](https://private-user-images.githubusercontent.com/2943071/322492663-9c2c9f1c-d626-415e-89ea-f6df35684f92.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5MjY2My05YzJjOWYxYy1kNjI2LTQxNWUtODllYS1mNmRmMzU2ODRmOTIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ODM0MzZjNjU2ODA3NTViOWU4Y2Y0ZGQzNzIzNmM4MWIzNDU5NDQ3YmI4Y2M4ZTk0MDhmYzdiMjUzZjQwODgyZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.QTNlbpre697uGh36eOBChpmGQzwxJzXRhm_hTr1ijNU)

![](https://private-user-images.githubusercontent.com/2943071/322492702-53c89b80-3724-481d-9d08-9eed8bb43393.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5MjcwMi01M2M4OWI4MC0zNzI0LTQ4MWQtOWQwOC05ZWVkOGJiNDMzOTMucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9M2FlNjEyYWUyMmVlNThkMzMyNmJkNzI1NGE3Nzk3N2IxNWIxZTM5NjViMDQ5NDc4NmUxZmZiZDdkNzdmM2RlZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.k9q_IUSBaH8tYiJ22-AlVKlMXX_DZIjkpboUXBTA5aI)
* Press "WIN" button on your keyboard, or click the "Start" menu manually
* Start typing "env", and the first thing that comes up in the search will be "Edit the system environment variables". Press Enter to open that

![](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/wiki/images/spotify_004_env.PNG)

* Click "Environment Variables..." button

![](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/wiki/images/spotify_005_env.PNG)

* On "User variables for ..." tab, click "New..." button

![](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/wiki/images/spotify_006_env.PNG)

* For "Variable name:" type SPOTIFY_CLIENT_ID
* For "Variable value:" copy "Client ID" value from the Spotify App Dashboard

![](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/wiki/images/spotify_007_env_clientid.PNG)

* Press OK and you will be redirected back to "Environment Variables" window
* Repeat step 9 to create a new Environment variable
* For "Variable name:" type SPOTIFY_CLIENT_SECRET
* For "Variable value:" press "View client secret" on the Dashboard and copy the shown value

![](https://private-user-images.githubusercontent.com/2943071/322493559-b788c179-42e9-4de1-9202-ff444d2bc847.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5MzU1OS1iNzg4YzE3OS00MmU5LTRkZTEtOTIwMi1mZjQ0NGQyYmM4NDcucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9Y2ZhMjk1MDI3MmVlM2UyZjFkOGU4NjM4YTY2NmZkZThiOWM3NzcyOGVkYTQwMGM3MGVkODlmMzA0MWQ5MmQwNCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.dC29va9YWxMWBy_SI4Eo8kKSAoFVtld45rsfkrqX3Ig)

* Press OK. You should have both variables as your User variables for USERNAME

![](https://github.com/KumoKairo/Spotify-Twitch-Song-Requests/wiki/images/spotify_009_env_clientsecret.PNG)

* Double check that Redirect URIs have the required value of http://localhost:8888/callback

![](https://private-user-images.githubusercontent.com/2943071/322494238-01f07950-2aa5-44f7-ad6a-2a24b875de23.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDY3MzU4MjAsIm5iZiI6MTc0NjczNTUyMCwicGF0aCI6Ii8yOTQzMDcxLzMyMjQ5NDIzOC0wMWYwNzk1MC0yYWE1LTQ0ZjctYWQ2YS0yYTI0Yjg3NWRlMjMucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDUwOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA1MDhUMjAxODQwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9ODlhZDY5NGVhOTA4Y2NiNmIxZjMwYzg1NTAzNjJlMTA2MTQ0YTlhN2IyMjdlYTEwN2FmMWMyYWJjNTIzZTViNiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.QyfsQL7oI55dmK71xEvwS8nQdnwfmx4AZJZNzwC7RVA)

You're done with Spotify connection.