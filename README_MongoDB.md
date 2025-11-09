# 📘 Tasca S2.04. Consultes MongoDB – Restaurants (NOU)

## 🧩 Descripción

Este repositorio contiene los ejercicios correspondientes a la **Tasca S2.04 – Consultes MongoDB (Restaurants)** del **Sprint 2** de la especialización en **Java** de la **IT Academy**.

El objetivo de esta práctica es **dominar la realización de consultas en MongoDB** utilizando la colección **`restaurants`** de la ciudad de **Nueva York**, aplicando filtros, proyecciones, operadores lógicos, operadores de comparación y ordenaciones.

---

## 🍽️ Colección utilizada

- **Colección:** `restaurants`
- **Ciudad:** Nueva York

Cada documento de la colección contiene información sobre restaurantes, incluyendo campos como:
- `restaurant_id`
- `name`
- `borough`
- `cuisine`
- `address`
- `grades` (array de evaluaciones con `grade`, `score` y `date`)
- `coord` (coordenadas geográficas)

---

## 📄 Consultas solicitadas

1. Mostrar **todos los documentos** en la colección `restaurants`.
2. Mostrar `restaurant_id`, `name`, `borough` y `cuisine` para todos los documentos.
3. Mostrar `restaurant_id`, `name`, `borough` y `cuisine`, **excluyendo** el campo `_id`.
4. Mostrar `restaurant_id`, `name`, `borough` y **zip code**, excluyendo `_id`.
5. Mostrar todos los restaurantes que están en el **Bronx**.
6. Mostrar los **primeros 5** restaurantes del Bronx.
7. Mostrar los **siguientes 5** restaurantes del Bronx (saltando los primeros 5).
8. Encontrar los restaurantes con un **score > 90**.
9. Encontrar los restaurantes con un **score > 80 y < 100**.
10. Encontrar los restaurantes localizados con **latitud < -95.754168**.
11. Encontrar los restaurantes que **no preparan cocina “American”**, tienen **score > 70** y **longitud < -65.754168**.
12. Repetir la consulta anterior **sin usar `$and`**.
13. Encontrar los restaurantes que **no preparan cocina “American”**, tienen **grado “A”**, **no pertenecen a Brooklyn**, y ordenar por `cuisine` descendente.
14. Mostrar `restaurant_id`, `name`, `borough` y `cuisine` de los restaurantes cuyo nombre **empieza por “Wil”**.
15. Mostrar los mismos campos para los restaurantes cuyo nombre **termina con “ces”**.
16. Mostrar los mismos campos para los restaurantes cuyo nombre **contiene “Reg”** en alguna parte.
17. Mostrar los restaurantes del **Bronx** que preparan **comida americana o china**.
18. Mostrar `restaurant_id`, `name`, `borough` y `cuisine` de los restaurantes que pertenecen a **Staten Island, Queens, Bronx o Brooklyn**.
19. Mostrar los mismos campos de los restaurantes que **no pertenecen** a esas zonas.
20. Mostrar los restaurantes que tienen un **marcador ≤ 10**.
21. Mostrar los restaurantes que preparan **pescado excepto “American” y “Chinese”**, o cuyo nombre **empieza con “Wil”**.
22. Mostrar `restaurant_id`, `name` y `grades` de los restaurantes con **grado “A”** y **score 11** en fecha `ISODate("2014-08-11T00:00:00Z")`.
23. Mostrar los mismos campos de los restaurantes cuyo **segundo elemento en `grades`** tiene **grado “A”**, **score 9** y **fecha “2014-08-11T00:00:00Z”**.
24. Mostrar `restaurant_id`, `name`, `address` y coordenadas (`coord`) donde el **segundo valor** de `coord` esté entre **42 y 52**.
25. Ordenar los restaurantes por `name` en **orden ascendente**.
26. Ordenar los restaurantes por `name` en **orden descendente**.
27. Ordenar los restaurantes por `cuisine` ascendente y dentro de la misma, por `borough` descendente.
28. Mostrar todas las direcciones que **no contengan el campo `street`**.
29. Seleccionar todos los documentos donde el valor de `coord` sea **Double**.
30. Mostrar `restaurant_id`, `name` y `grades` donde el **score % 7 = 0**.
31. Mostrar `name`, `borough`, longitud, latitud y `cuisine` donde el nombre contenga **“mon”**.
32. Mostrar los mismos campos donde el nombre comience con **“Mad”**.


---

## 💻 Tecnologías utilizadas

- **MongoDB 6.x**
- **MongoDB Compass**
- **Git & GitHub**

---

## 📚 Contenido del repositorio

El repositorio incluye:
- Archivo `.json` con la **colección `restaurants`** de Nueva York.  
- Archivo `.js` o `.mongo` con todas las consultas desarrolladas.  
- Capturas de pantalla con resultados de las consultas.  
- Documentación de apoyo y descripción de cada query.  

---

## 🛠️ Instalación

Importa la colección `restaurants` en **MongoDB Compass** o mediante `mongoimport`.

---

## ▶️ Ejecución

1. Inicia **MongoDB** o **MongoDB Atlas**.  
2. Carga la base de datos `restaurants`.  
3. Ejecuta las consultas en tu entorno preferido (`Compass`, `mongosh`, o extensión de VS Code`).  
4. Comprueba los resultados de cada query y analiza los filtros aplicados.

---

## 🤝 Autoría

Proyecto desarrollado por **Jordi**  
como parte del itinerario de especialización en **Java – IT Academy**.
