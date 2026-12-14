# Open House Management Platform

At NUST SEECS, final-year project evaluation involves more than collecting scores. Evaluators need to state preferences and find their assigned projects. Student groups need to maintain the project details those evaluators see.

My team and I designed and implemented these workflows in Laravel and Blade. The [routes](routes/web.php) show how each role reaches its part of the application.

| Role | Work in the application |
|---|---|
| Evaluator | Set preferences, review assigned projects and submit scores. |
| Final-year project group | View the project-group dashboard and edit project details. |
| Administrator | View the administration dashboard and assign project locations. |
| Student | View the student dashboard. |

The [Laravel route definitions](routes/web.php) show how the application connects each role to its controllers. [Local setup](SETUP.md) covers the PHP, database, and frontend asset requirements.

The repository uses Laravel 10 with Blade, Vite for frontend assets, and MySQL for the documented local setup.
