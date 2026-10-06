# Database

## CRUD og eksempler

### Create

Create er en SQL command brugt for at lave en database eller en tabel, det står også for at indsætte data ind i tabellerne.

INSERT INTO tabelnavn (kolonne) VALUES ('Værdi');

### Read

Read er en SQL command brugt til at se alle værdier inde i en tabel så alt dataene inde i tabellen, man kan også bruge en WHERE modifyer hvor man kan søge efter specifikke Data så som ID mellem 1 og 100.

SELECT * FROM tabelnavn WHERE id BETWEEN 1 AND 100;

### Update

Update er en SQL command brugt til at opdatere forældet eller ukorrekt data som Fx en subscription som man har annulleret så er den false i stedet for true og man kan bruge denne command til at opdatere det.

UPDATE tabelnavn SET kolonne = 'ny_kolonne' WHERE id = 1;

### Delete

Delete er en SQL command brugt til at slette data som man ikke skal bruge mere.

DELETE FROM tabelnavn WHERE id = 1;

## Queries

En Query er en bruger der sender en command ind i databasen for at få et resultat tilbage

## Nøgler og relationer

### Primary Key

En Primary Key er en kolonne i en tabel som har en unik værdi, det er typisk et ID af en form men kan også være alle muglige andre værdier.

### Foreign Key

En Foreign Key er en værdi som matcher en værdi fra en anden tabel kaldet en Primary Key, den bliver brugt til at bygge relationer mellem tabeller og er hvordan man kan få data fra en tabel og en anden tabel ved at sammenligne en Foreign Key med en Primary Key.

### Many-To-One

En Many-To-One relation er en Primary Key som har relationer med mange forskellige Foreign Keys Fx mælkevejen har mange solsystemer og alle de solsystemer har planeter der tilhøre dem, hver sol har en Primary Key of planeterne har relation til den via en Foreign Key.

### Many-To-Many

Many-To-Many relationer er en version hvor hver Primary Key forbindes med mange Foreign Keys begge veje, Fx Bøger kan have mere end en forfatter og en forfatter kan have mere end en bog derfor er det en Many-To-Many.

## JOIN

### INNER JOIN

En INNER JOIN returnere kun rækker hvor værdierne fra begge tabeller matcher, altså hvor en Foreign Key og en Primary Key connecter og dem der ikke har en Foreign Key bliver ikke vist.

### LEFT JOIN

En LEFT JOIN returnere alle rækker fra den venstre tabel og matchene rækker fra den højre, det betyder at selv hvis den venstre tabel ikke har en partner bliver den stadig vist men det modsatte er ikke sandt medmindre man bruger en RIGHT JOIN i stedet.

### FULL OUTER JOIN

En FULL OUTER JOIN returnere alle rækker fra begge tabeller og kombinere dem med deres partnere, det betyder at hvis du vil have et fuldt overblik skal du bruge en FULL OUTER JOIN så du ser alt data i dine tabeller og ikke kun det der matcher.