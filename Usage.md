# Install

1. First, you will need to clone the repo.

```bash
gh repo clone https://github.com/SOuellette22/CSC3055_Final_Cook_Holtzman_Ouellette
```

2. Second, you will need to add a lib folder to the project directory with the following library jar files:

   - [Merrimack Util GitHub page](https://github.com/kisselz/merrimackutil)
   - [Bouncycastle Java Download page](https://www.bouncycastle.org/download/bouncy-castle-java/)

3. Finally, you will need Apache Ant to run this project.

   - Which will build the project

```bash
ant dist
```

---

# Usage

First, you must start the server after properly installing everything above. This can be done 1 of 2 ways:

1. Default Config:
   - This will start the server with the default config file already in the repo.
   ```
   java -jar dist/server.jar
   ```
2. Custom Config:
   - First, to do this, make sure that your config.json file is correctly formatted. This looks as follows;
   ```json
   {
      "port": "<port_num>",
      "debug": "<boolean_value_optional>",
      "database-file": "<path_you_want_database.json>",
      "users-file": "<path_you_want_users.json>",
      "audio-file": "<path_you_want_audio_save_file>"
   }
   ```
   - Then you will run this command;
   ```
   java -jar dist/server.jar --config "<file_path>"
   ```

Second, you will need to start up the client and run the following commands:

To pull up the option menus at anytime you can run 1 of the following two commands;

```
java -jar dist/client.jar
```
or
```
java -jar dist/client.jar --help
```

1. First, you will probably want to create a user by doing the following
   ```
   java -jar dist/client.jar --create --userName "<username>" --port "<port_num>" --ipAddress "<ip_address>"
   ```
   - After running this you are going to want to take that OPT code that it gives you and go to [freeOPT](https://freeotp.github.io/qrcode.html). You will want to first delete the default base32 secret and add the one you just copied, then set the cipher to SHA1, then set the type to timeout, and add an account name. The rest can stay as the default.

2. You can run any of the following commands (we recommend running the list command first to see what is in the database)

   I. Adding Songs to the database;
      - This will add this song to the database with the given name. This does have to be a .wav file how ever.
      ```
      java -jar dist/client.jar --add --userName "<username>" --songName "<song_name>" --songPath "<file_path>" --port "<port_num>" --ipAddress "<ip_address>"
      ```
   II. Playing a Song from the database;
      - This will play the given song name from the database.
      ```
      java -jar dist/client.jar --play --userName "<username>" --songName "<song_name>" --port "<port_num>" --ipAddress "<ip_address>"
      ```

   III. Listing all the songs in the database;
      - This will list all of the song names that are in the database.
      ```
      java -jar dist/client.jar --list --userName "<username>" --port "<port_num>" --ipAddress "<ip_address>"
      ```




