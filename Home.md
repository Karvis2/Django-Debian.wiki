# Django- sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikkeaa sovelluksenkehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![Tuotantoympäristön periaatekaavio](https://github.com/Karvis2/Django-Debian/blob/main/docs/Pictures/Periaatekaavio.png) 


**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Django- sovelluksen tietokantana on **postgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo WebSocket-yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustapalvelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-PostgreSQL-liikenne voidaan jättää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.