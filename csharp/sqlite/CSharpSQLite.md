# Uso di un database SQLite in un progetto C\#

## Configurazione progetto

1. Copiare i due file _System.Data.SQLite.dll_ e _System.Data.SQLite.xml_ nella cartella del progetto.

2. Aggiungere il riferimento al file _System.Data.SQLite.dll_ dalla finestra "Esplora soluzioni"

[[https://raw.githubusercontent.com/wiki/loristissino/loristissino-examples/csharp/sqlite/AddReference.png]]

[[https://raw.githubusercontent.com/wiki/loristissino/loristissino-examples/csharp/sqlite/AddReference_SQLite.png]]

3. Aggiungere il riferimento a _System.Configuration_:

[[https://raw.githubusercontent.com/wiki/loristissino/loristissino-examples/csharp/sqlite/AddReference_SystemConfiguration.png]]

4. Aggiungere tra le direttive iniziali:

```c#
using System.Data.SQLite;
using System.Configuration;
```

## Uso di un database

Per usare un database è necessario creare un'istanza di `SQLiteConnection`, il cui costruttore prevede che si debba specificare una stringa di connessione indicante, tra l'altro, il percorso del file del database. Al fine di rendere facilmente portabile l'applicazione, è conveniente memorizzare questa informazione nel file di configurazione dell'applicazione, _App.config_.

Il file si presenta così:

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
        <startup> 
            <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
        </startup>
    </configuration>

Si dovrà aggiungere la parte relativa alle impostazioni che ci servono:

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
        <startup> 
            <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
        </startup>
        <appSettings>
            <add key="dbConnectionString" value="Data Source=people.sqlite;Version=3;"/>
        </appSettings>    
    </configuration>

Notare che il nome (con eventualmente il percorso per arrivarci) del file è compreso nella stringa di connessione. Adattarlo alle proprie esigenze. In assenza di percorso viene assunto che il file si trovi nella stessa cartella del programma eseguibile.

La creazione e l'uso dell'istanza avvengono in questo modo:

    SQLiteConnection dbC;
    dbC = new SQLiteConnection(ConfigurationManager.AppSettings.Get("dbConnectionString"));
    dbC.Open();

    // istruzioni per l'accesso ai dati

    dbC.Close();

## Query di selezione

Le query di selezione possono essere implementate in questo modo:

    string sql;
    SQLiteCommand command;

    sql = "SELECT * FROM friends order by name asc";
    command = new SQLiteCommand(sql, dbC);
    SQLiteDataReader reader = command.ExecuteReader();
    while (reader.Read())
        Console.WriteLine("Name: {0}, City: {1}", reader["name"], reader["city"]);


Nel caso vi siano dei parametri, è importante non concatenarli direttamente nella string di query, ma utilizzare invece dei segnaposto:

    sql = "SELECT * FROM friends where city=@city order by name asc";
    command = new SQLiteCommand(sql, dbC);
    command.Parameters.AddWithValue("@city", "Pordenone");

    SQLiteDataReader reader = command.ExecuteReader();
    while (reader.Read())
        Console.WriteLine("Name: {0}, City: {1}", reader["name"], reader["city"]);


Altri tipi di query (ad esempio per l'inserimento di dati nel database) possono essere eseguite con il metodo _ExecuteNonQuery()_:

    string name = "Michele";
    string city = "Treviso";

    command = new SQLiteCommand("INSERT INTO friends (name, city) VALUES (@name,@city)", dbC);
    command.Parameters.AddWithValue("@name", name);
    command.Parameters.AddWithValue("@city", city);
    try {
        command.ExecuteNonQuery();
        Console.WriteLine("Inserimento riuscito");
    }
    catch (Exception ex) {
        Console.WriteLine("Inserimento non riuscito");
    }    

