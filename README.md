# Open House Management Platform

My team and I built a Laravel and Blade application for final-year project evaluation at NUST SEECS. Student groups maintain their project details, administrators assign locations and evaluators can record preferences, find assigned projects and submit scores.

I worked on the design and implementation across these roles. The [application routes](routes/web.php) show how the workflows fit together.

| Role | Work in the application |
|---|---|
| Evaluator | Set preferences, review assigned projects and submit scores. |
| Final-year project group | View the project-group dashboard and edit project details. |
| Administrator | View the administration dashboard and assign project locations. |
| Student | View the student dashboard. |

The [Laravel route definitions](routes/web.php) show how the application connects each role to its controllers. [Local setup](SETUP.md) covers the PHP, database, and frontend asset requirements.

The repository uses Laravel 10 with Blade, Vite for frontend assets, and MySQL for the documented local setup.
