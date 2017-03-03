Het maken van eeen CRUD

Install Xampp

 php -r "readfile('https://symfony.com/installer');" > symfony

Indien dit niet werkt dan moet je de Globale Variable moeten aanpassen. Dit kan je doen via “eigenschappen” van de PC, daarna “geavanceerde instellingen” en op het tabblad “geavanceerd” kun je de “omgevings variabelen” 

vervolgens in CMD 

cd /xampp/htdocs/
	php symfony new my_project_name

na het aanmaken van dit project moet je via de cmd gaan naar   CD /xampp/htdocs/projectnaam

test nu of dit werkt door in de CMD het commando  php bin/console server:run  uit te voeren en vervolgens in de browser bij 	http://localhost:8000 te kijken of er symfony te zien is

ga vervolgens naar /app/config/parameters.yml  en pas de volgende gegevens aan

parameters:
    database_host: 127.0.0.1
    database_port: null
    database_name: projectnaam
    database_user: root
    database_password: null

maak nu een database aan via  php bin/console doctrine:database:create  

(maak vervolgens een aparte bundle aan om je werk in een aparte dir via 	php bin/console generate:bundle    de naam moet altijd endigen met bundle)


We gaan nu de blauwdruk (entity) van de te maken tabel in bovenstaande database aanmaken   via   php bin/console doctrine:generate:entity

Volg in entity de instructies, kies voor annotations en geef de juiste veldnamen en hun vorm (string, float, date enz., lengte) aan. 
Aan het einde zal er een entity gecreëerd worden.

voor het toevoegen van files :

https://github.com/Baxor123/symfony/wiki/toevoegen-van-symfony-bestanden


php bin/console doctrine:schema:create    of als je een wijziging wilt maken: php bin/console doctrine:schema:update --force
Nu word er een table in je database aangemaakt of aangepast.


Leg de relaties “many to one”  tussen objecten  dit moet in project/src/appblunde  of wat je ook hebt aangemaakt/enity en leg dan de links

als je een wijziging wilt maken: php bin/console doctrine:schema:update --force

php bin/console generate:doctrine:crud

Er kunnen nog wat keuzes gemaakt worden (of je ook write en update wilt gebruiken).



Controleer of de CRUD er is door url:  http://localhost:8000/products waarin product de naam van jouw gekozen AppBundle:products    is....
Hiervoor moet wel je server draaien (php bin/console server:run)....


Gebruik FosUserBundle om uw toegangsbeheer te regelen zie hiervoor symfony documentatie. 
http://symfony.com/doc/current/bundles/FOSUserBundle/index.html




installing bootstrap:   maak aan in : web/bundles/app  plak hier de download van bootstrap

index.html.twig is je homepagina  (kan je renamen naar base.html	

hierna kan je zelf kiezen wat je andere pagina zijn en dit aanpassen

PAS NU zelf de pagina´s aan   *je kan geen a href bla.html meer doen* nu is het gewoon a href bla


voeg nu de  symfony 2 webshop toe en pas dit aan


base.html.twig

product: index.html.twig   main page  (kan ook bekend staan als index.html


in map default, default.html.twig

bij shopping cart:

checkout.html.twig
index.html.twig van shopping cart
