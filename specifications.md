
Spec: 

-BE : generalAPI
-FE : angular + bootstrap CSS
-DB : mysql

tables:
    users: ID , anme , passwd, role,    reg, last,status, addres,
    pizzas: ID, tittle, description, ckal, price, image, status,
    orders: Id, userID, date,shipingMode, payMode, status, 
    orderItems: ID orderID, pizzaID, amount, price,

Role: 
    -user: reg, login, logout, pizzalist, cart, order, ordersHistory, ProfileUpdate, passwordUpdate
    -admin: Login, Logout,ProfileUpdate, passwordUpdate, pizzaCRUD, usersCRUD(with role managment), ordersCRUD, statistics


File upload : pizzas(1Image/pizza)

email sending: registration, neworder, orderStatusChange

responsive: desktop, tablet, mobile

theme: light / dark mode 

Service:
    -api
    -auth
    -message
    -theme




