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

## Nøgler og relationer

## JOIN