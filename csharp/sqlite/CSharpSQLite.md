# Uso di un database SQLite in un progetto C\#

## File necessari

Nel sito [sqlite.org](http://system.data.sqlite.org/index.html/doc/trunk/www/downloads.wiki) si possono recuperare i due file necessari per un progetto C# che si basa su file SQLite, _System.Data.SQLite.dll_ e _System.Data.SQLite.xml_. I due file sono compresi nei file zip indicati nelle sezioni **Precompiled Statically-Linked Binaries for 64-bit Windows** o **Precompiled Statically-Linked Binaries for 32-bit Windows**. Scegliere la versione desiderata, facendo attenzione anche alla versione del framework .NET, scompattare i file zip ed estrarre i due file indicati.

## Configurazione progetto

1. Copiare i due file _System.Data.SQLite.dll_ e _System.Data.SQLite.xml_ nella cartella del progetto (o della soluzione).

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

5. Impostare correttamente la piattaforma e il target per il progetto (_Progetto_ / _Proprietà di SQLite_), a seconda delle proprie necessità:

[[https://raw.githubusercontent.com/wiki/loristissino/loristissino-examples/csharp/sqlite/Platform.png]]

[[https://raw.githubusercontent.com/wiki/loristissino/loristissino-examples/csharp/sqlite/Target.png]]

## Uso di un database

Per usare un database è necessario creare un'istanza di `SQLiteConnection`, il cui costruttore prevede che si debba specificare una stringa di connessione indicante, tra l'altro, il percorso del file del database. Al fine di rendere facilmente portabile l'applicazione, è conveniente memorizzare questa informazione nel file di configurazione dell'applicazione, _App.config_ (che si trova tra i file elencati nella finestra _Visualizza_ / _Esplora Soluzioni_).

Il file si presenta così:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>
</configuration>
```

Si dovrà aggiungere la parte relativa alle impostazioni che ci servono:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>
    <appSettings>
        <add key="dbConnectionString" value="Data Source=people.sqlite;Version=3;"/>
    </appSettings>    
</configuration>
```

Notare che il nome del file (con eventualmente il percorso per arrivarci) è compreso nella stringa di connessione. Adattarlo alle proprie esigenze. In assenza di percorso viene assunto che il file si trovi nella stessa cartella del programma eseguibile.

La creazione e l'uso dell'istanza avvengono in questo modo:

```c#
SQLiteConnection dbC;
dbC = new SQLiteConnection(ConfigurationManager.AppSettings.Get("dbConnectionString"));
dbC.Open();

// istruzioni per l'accesso ai dati

dbC.Close();
```

## Query di selezione

Le query di selezione possono essere implementate in questo modo:

```c#
string sql;
SQLiteCommand command;

sql = "SELECT * FROM friends order by name asc";
command = new SQLiteCommand(sql, dbC);
SQLiteDataReader reader = command.ExecuteReader();
while (reader.Read())
    Console.WriteLine("Name: {0}, City: {1}", reader["name"], reader["city"]);
```

Nel caso vi siano dei parametri, è importante non concatenarli direttamente nella string di query, ma utilizzare invece dei segnaposto (_prepared statements_):

```c#
sql = "SELECT * FROM friends where city=@city order by name asc";
command = new SQLiteCommand(sql, dbC);
command.Parameters.AddWithValue("@city", "Pordenone");

SQLiteDataReader reader = command.ExecuteReader();
while (reader.Read())
    Console.WriteLine("Name: {0}, City: {1}", reader["name"], reader["city"]);
```

## Query di altro tipo

Altri tipi di query (ad esempio per l'inserimento di dati nel database) possono essere eseguite con il metodo `ExecuteNonQuery()`:

```c#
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
```

## Uso del costruttore _SQLiteCommand_ senza parametri

Quando il codice SQL deve essere impostato in base ad una condizione, può essere comodo creare un'istanza di _SQLiteCommand_ usando il costruttore senza parametri:

```c#
string sql;
SQLiteCommand command;

command = new SQLiteCommand();
command.Connection = dbC;

command.Parameters.AddWithValue(...);
command.Parameters.AddWithValue(...);

if (IsNew)
{
    sql = "INSERT INTO ...";
}
else
{
    sql = "UPDATE ... WHERE rowid=@pk";
    command.Parameters.AddWithValue("@pk", Pk);
}

command.CommandText = sql;
command.ExecuteNonQuery();
```
