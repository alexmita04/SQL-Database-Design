# Bază de Date pentru Recenzii Cărți

## Descriere

Acest proiect reprezintă o bază de date dedicată domeniului literar, dezvoltată pentru gestionarea recenziilor cărților, autorilor, editurilor și utilizatorilor. Proiectul a fost realizat în cadrul cursului de Baze de Date de la Universitatea din București, Facultatea de Matematică și Informatică.

## Caracteristici

- **Design complet**: Schema bazei de date a fost proiectată integral de la zero, incluzând diagrama entitate-relație și modelul relațional
- **Gestionare completă a informațiilor**: Cărți, autori, edituri, genuri literare, premii, filme adaptate și recenzii
- **Sistem de recenzii**: Utilizatorii pot evalua cărțile (0-5 stele) și pot lăsa comentarii
- **Tracking dispozitive**: Monitorizarea dispozitivelor utilizate pentru accesare
- **Constrângeri de integritate**: Validări complexe pentru asigurarea consistenței datelor

## Tehnologii Utilizate

- **MySQL** - sistem de gestionare a bazelor de date
- **PopSQL** - mediu de dezvoltare pentru scrierea și administrarea bazei de date

## Structura Bazei de Date

Baza de date conține 9 tabele principale:

- **CARTI** - informații despre cărți (ISBN, titlu, număr pagini, descriere)
- **AUTORI** - detalii despre autori
- **EDITURI** - informații despre case de editură
- **GENURI** - clasificare pe genuri literare
- **UTILIZATORI** - conturi utilizatori
- **RECENZII** - evaluări și comentarii
- **PREMII** - premii acordate cărților
- **FILME** - adaptări cinematografice
- **DISPOZITIVE** - dispozitive utilizate de useri

## Autor

**Mita Alexandru-Șerban**  
Universitatea din București  
Facultatea de Matematică și Informatică

**Profesor Coordonator**: Vasile Silviu-Laurențiu

![Diagrama](Diagrama.png)
