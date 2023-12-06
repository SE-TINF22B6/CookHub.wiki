> [!note]
> At the day of release CooKHub must provide at least 20 differnet full recipes. <br>
This wiki page is intended to gather all information and recipes as well as compilate the base information which are needed for database entities and structure.


## 🖫 Recipe Database Scheme

| Attribut            | Beschreibung                                | Datentyp           | Beispiel                      |
|---------------------|---------------------------------------------|--------------------|-------------------------------|
| RezeptID            | Eindeutige Identifikationsnummer            | Integer            | 1                             |
| Name                | Name des Rezepts                            | String             | Spaghetti Aglio e Olio        |
| Kategorie           | Art des Gerichts (z.B. Vorspeise, Hauptgang)| String             | Hauptgericht                  |
| Schwierigkeitsgrad  | Einstufung der Schwierigkeit                | String             | Gering, Mittel, Hoch          |
| Zubereitungszeit    | Geschätzte Zeit für die Zubereitung         | Integer (Minuten)  | 30                            |
| Portionen           | Anzahl der Portionen                        | Integer            | 4                             |
| Zutaten             | Liste der Zutaten                           | Text/Liste         | Knoblauch, Olivenöl, Spaghetti|
| Anleitung           | Schritt-für-Schritt-Anweisungen             | Text               | Knoblauch in Olivenöl anbraten|
| Ernährungsinfos     | Nährwertangaben pro Portion                 | Text/Liste         | 500 Kalorien, 20g Protein     |
| Bild                | Bild des fertigen Gerichts                  | Bild-URL/Blob      | bild_url.jpg                  |
| Autor               | Ersteller des Rezepts                       | String             | Max Mustermann                |
| Erstellungsdatum    | Datum der Rezepterstellung                  | Datum              | 2021-06-15                    |
| Anmerkungen         | Zusätzliche Anmerkungen oder Tipps          | Text               | Am besten mit frischem Basilikum servieren |


## ➡ Recipes Ideas

1. Spaghetti Bolognese (medium) - With beef, tomato, basil, oregano
1. Käsespätzle (medium) - Homemade spaetzle with cheese sauce.
1. Vegetarian Burger (medium) - Burger with homemade vegetable patties.
1. Caprese Salad (low) - Tomatoes, mozzarella, basil, olive oil.
1. Chicken Curry (high) - Spiced curry with chicken and coconut milk.
1. Ratatouille (high) - French vegetable dish with eggplant, zucchini, and bell pepper.
1. Bruschetta (low) - Toasted bread with tomatoes, garlic, and basil.
1. Gazpacho (low) - Cold Spanish vegetable soup, ideal for hot days.
1. Risotto (medium) - Creamy Italian rice dish, can be varied with mushrooms or vegetables.
1. Beef Stroganoff (medium) - Russian beef dish in cream sauce.
1. Classic Chili con Carne (high) - Stew with meat, beans, and tomatoes.
1. Quiche Lorraine (medium) - French bacon pie.
1. Gyros with Tzatziki (high) - Greek dish with marinated meat and yogurt sauce.
1. Paella (high) - Spanish rice dish with seafood or meat.
1. Falafel with Hummus (medium) - Middle Eastern chickpea balls with chickpea cream.
1. Bibimbap (medium) - Korean rice bowl with vegetables, meat, and egg.
1. Pad Thai (medium) - Thai noodles with tofu, vegetables, and peanuts.
1. Lasagna (high) - Layered noodle casserole with Bolognese and béchamel sauce.
1. Tom Kha Gai (medium) - Thai coconut chicken soup.
1. Tiramisu (medium) - Italian dessert with mascarpone and espresso.


## ✅ Full Recipes

### 🍴 Spaghetti Bolognese (medium) - With beef, tomato, basil, oregano

#### Ingredients:

* 400g spaghetti
* 500g ground beef
* 2 tablespoons olive oil
* 1 large onion, finely chopped
* 2 garlic cloves, minced
* 800g canned crushed tomatoes
* 2 tablespoons tomato paste
* 1 teaspoon dried oregano
* 1 teaspoon dried basil
* Salt and pepper, to taste
* Fresh basil leaves, for garnish
* Grated Parmesan cheese, for serving

#### Instructions:

1. **Prepare the Pasta:** Cook the spaghetti according to the package instructions until al dente. Drain and set aside.

1. **Cook the Meat:** Heat the olive oil in a large skillet over medium heat. Add the ground beef and cook until browned, breaking it apart with a spoon. Drain any excess fat.

1. **Add Aromatics:** Add the chopped onion and minced garlic to the skillet with the beef. Cook until the onions are soft and translucent.

1. **Make the Sauce:** Stir in the crushed tomatoes and tomato paste. Add the dried oregano and basil, and season with salt and pepper. Let the sauce simmer for about 20 minutes, stirring occasionally, until it thickens slightly.

1. **Combine:** Add the cooked spaghetti to the sauce and toss to combine. Let it cook for another 2-3 minutes so the pasta absorbs some of the sauce flavors.

1. **Serve:** Serve the spaghetti Bolognese hot, garnished with fresh basil leaves and grated Parmesan cheese on top.

#### Additional Information:

This dish is a wonderful combination of simple ingredients that come together to create a hearty and satisfying meal. Enjoy your cooking experience!


### 🍴 Käsespätzle (medium) - Homemade spaetzle with cheese sauce.
### 🍴 Vegetarian Burger (medium) - Burger with homemade vegetable patties.
### 🍴 Caprese Salad (low) - Tomatoes, mozzarella, basil, olive oil.
### 🍴 Chicken Curry (high) - Spiced curry with chicken and coconut milk.
### 🍴 Ratatouille (high) - French vegetable dish with eggplant, zucchini, and bell pepper.
### 🍴 Bruschetta (low) - Toasted bread with tomatoes, garlic, and basil.
### 🍴 Gazpacho (low) - Cold Spanish vegetable soup, ideal for hot days.
### 🍴 Risotto (medium) - Creamy Italian rice dish, can be varied with mushrooms or vegetables.
### 🍴 Beef Stroganoff (medium) - Russian beef dish in cream sauce.
### 🍴 Classic Chili con Carne (high) - Stew with meat, beans, and tomatoes.
### 🍴 Quiche Lorraine (medium) - French bacon pie.
### 🍴 Gyros with Tzatziki (high) - Greek dish with marinated meat and yogurt sauce.
### 🍴 Paella (high) - Spanish rice dish with seafood or meat.
### 🍴 Falafel with Hummus (medium) - Middle Eastern chickpea balls with chickpea cream.
### 🍴 Bibimbap (medium) - Korean rice bowl with vegetables, meat, and egg.
### 🍴 Pad Thai (medium) - Thai noodles with tofu, vegetables, and peanuts.
### 🍴 Lasagna (high) - Layered noodle casserole with Bolognese and béchamel sauce.
### 🍴 Tom Kha Gai (medium) - Thai coconut chicken soup.
### 🍴 Tiramisu (medium) - Italian dessert with mascarpone and espresso.

## Recipe Prototype
<br>

![MyRecipes Prototype](https://github.com/SE-TINF22B6/CookHub/assets/113697513/76da6997-7e2b-4146-965b-f34f6ed3326e)
