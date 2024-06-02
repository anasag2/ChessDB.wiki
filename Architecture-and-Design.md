Architecture.

System overview:
The system consists of three main components, admin interface, trainer interface and the database.
The admin manages groups, tournaments, courses and trainers.
While trainers handle lectures attendance and group activities.
The database serves as the central repository for the all the data.

Components: 
User authentication for both the admin and the trainer through the log in screen.

Admin interface, enable the admin to register trainers, add schools, create courses, manage tournaments, create and modify forms, and enlist study subjects.

Trainer interface, enables the trainer to manage lectures, add students, take attendance, and register students into newly created groups.
 Trainers are also responsible for maintaining lectures summarizations, and selecting subjects and levels depending on the group.

Database, the central repository for all the data including group information, course content, lecture records, and tournament registrations in addition to all the user details.
Ensures data integrity and consistency through firebase across all given interactions.

Dataflow, both admins and trainers interact with the system through the respective interfaces, performing various management and organizational tasks.
![IMG_DA232068D99E-1](https://github.com/anasag2/ChessDB/assets/133634411/b12ef3b7-a6aa-4af8-868e-de7600eaaee4)

All actions and changes are stored in the data base ensuring all details are always up to date.
