# Esempio su costruttori ed eccezioni

## Introduzione

Immaginiamo di avere una classe `Book` così definita:

    using System;

    namespace Library
    {
        class Book
        {
            string _title;

            public Book(string title){
                Title = title;
            }

            public string Title {
                get {
                    return _title;
                }
                set {
                    if (value.Length<3){
                        throw new Exception("Invalid Title");
                    }
                    _title = value;
                }
            }

            public override string ToString(){
                return Title;
            }


        }
    }


e un programma che ne fa uso in questo modo:

    using System;

    namespace Library
    {
        class Program
        {
            static void Main(string[] args)
            {
                Console.WriteLine("My Library");
                Book b1 = new Book("Learning C#");
                Console.WriteLine(b1);
                Book b2 = new Book("L");
                Console.WriteLine(b2);
            }
        }
    }

Che cosa ci aspetteremmo al momento dell'esecuzione? Sarà visualizzato il titolo del libro `b2`?

No, naturalmente:

    $ dotnet run
    My Library
    Learning C#

    Unhandled Exception: System.Exception: Invalid Title
       at Library.Book.set_Title(String value) in /home/loris/dotnet/Library/Book.cs:line 21
       at Library.Book..ctor(String title) in /home/loris/dotnet/Library/Book.cs:line 10
       at Library.Program.Main(String[] args) in /home/loris/dotnet/Library/Program.cs:line 12

Il problema naturalmente è riconducibile al fatto che non si può sapere in anticipo se l'input dell'utente sarà corretto. Si immagini il seguente codice per il metodo Main:

    static void Main(string[] args)
    {
        string title;
        Book b;
        Console.WriteLine("My Library");

        while (true) {
            Console.Write("Title? ");
            title = Console.ReadLine();
            b = new Book(title);
            Console.WriteLine("New book: «{0}»", b);
        }
    }

L'esecuzione si interromperà al primo input non valido:

    $ dotnet run
    My Library
    Title? Learning C#
    «New book: Learning C#»
    Title? Learning Java
    «New book: Learning Java»
    Title? L

    Unhandled Exception: System.Exception: Invalid Title
       at Library.Book.set_Title(String value) in /home/loris/dotnet/Library/Book.cs:line 21
       at Library.Book..ctor(String title) in /home/loris/dotnet/Library/Book.cs:line 10
       at Library.Program.Main(String[] args) in /home/loris/dotnet/Library/Program.cs:line 16
       
## Uso di try... catch

La soluzione consiste nel racchiudere il codice che potrebbe dare problemi durante l'esecuzione in un blocco `try` ... `catch`:

    static void Main(string[] args)
    {
        string title;
        Book b;
        Console.WriteLine("My Library");

        while (true) {
            Console.Write("Title? ");
            title = Console.ReadLine();

            try {
                b = new Book(title);
                Console.WriteLine("New book: «{0}»", b);
            }
            catch (Exception exception) {
                Console.WriteLine("Book NOT registered.");
            }
        }
    }

L'esecuzione così fila liscia, come ci aspetteremmo...

    $ dotnet run
    My Library
    Title? Learning C#
    New book: «Learning C#»
    Title? Learning Java
    New book: «Learning Java»
    Title? L
    Book NOT registered.
    Invalid Title
    Title? Learning Python
    New book: «Learning Python»

