# Database Structure

In my database structure, I have three collections: users, trips, and bookings. Users can select a trip, choose availability and room type, and their booking details are stored in the bookings collection.

For data types, I use the following based on my input fields:

- **String:** for text.
- **Int32:** for numbers.
- **Array:** for availability dates since users can choose from available dates.
- **Object:** I have an object within an array to store the start and end dates.

> It's important to note that I am using MongoDB as my database system.

### Trips collection in MongoDB

<img src="./img/db-trips.jpg" width="100%" alt="Collection trips">

### Users collection in MongoDB

<img src="./img/db-users.jpg" width="50%" alt="Collection users">

### Bookings collection in MongoDB

<img src="./img/db-bookings.jpg" width="50%" alt="Collection bookings">

> References:
>
> - https://www.mongodb.com
