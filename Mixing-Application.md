## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
The objective of this project is to create a unique, arguably niche, mixing application. Given drinks and ingredients, the user would have different beverage options presented to them. The the user would be able to process the initial drinks/ingredients with the use of Optical Text Recognition. With a snapshot of the drinks/ingredients provided, the app would be able to discern the available products and generate the different mixes. More in-depth features could include different filters for generating recipes.  Another feature that could be examined is the ability to update prices of different drinks/ingredients. 

#### Audience
The app is targeting young adults with the desire to explore new and exciting mixes. The app is aimed towards those who often host social events. As a result, it is implied that the audience has a decent amount of disposable income. Still, social events range from small to large so even those who are only hosting a small "get together" would find the application useful. The app would additionally help users budget themselves durning planning. 

#### Experience
The user would open the app to a homepage. After proceeding from the home screen, the user is first presented to the camera. This camera would be ready to use. If the user decides to take a picture of different drinks, the app would generate the relevant recipes. The user would also have options to manually add ingredients. From there, the user can save/favorite the various recipes that interest them. The user would also be able to save the initial drinks for future use. Pressing a bar button to the left would then present the user with different favorited drinks.  Pressing the bar button to the right would allow users to access the database of mixes. Users can also enable filters to narrow down generated mixes, such as batch size and monetary costs. Swipe functionality would be idea if time permits. 
[Back to top ^](#)

---

### Technical

#### Screens
* Initial Screen
* Photography Screen
* Add Ingredients Screen
* Recommended Mixes Screen
* Favorited/Saved Screen
* Database Access Screen

#### External services
* Google Vision API
* Drinks Database

#### Views, View Controllers, and other Classes
* Views
  * Homepage View
  * Camera View
  * Additional Ingredients View
  * Filter View
  * Save/Favorite View
  * Recipe View
  * Search Screen View
  * Database Access View
* View Controllers
  * Homepage View
  * Camera Flow View
  * Save/Favorite Access View
  * Database Access View
* Other Classes
  * [list any other classes you will need]

#### Data models
* [list all Firebase data models your app will need]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1 (Two Days)
_planning your app_
* Implement Homepage (2 hours)
* Implement Camera (4 hours)
* Implement Google Vision (4 hours)


#### Week 2
_finishing a usable build_
* Implement Database Parse/Access (4 hours)
* Implement Recipe Selector (linking Google Vision and the Database) (5 hours)
* Implement Save + Favorite Feature (4 hours)
* Implement Manual Ingredients Entry (3 hours)
* Deal with inevtiable problems (10 hours)

#### Week 3
* Implement Database Access (4 hours)
* Adding Monetary Information for different ingredients (3 hours)
* Implement Filter Function (5 hours)
* Deal with inevitable problems (10 hours)
* Polish

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)  