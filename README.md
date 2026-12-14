# Open House Management Platform

I worked with my team on how students, project groups, evaluators and administrators would coordinate final-year project evaluations at NUST SEECS. We built the workflows in Laravel and Blade. The evaluator’s path runs from setting preferences to opening an assigned project and submitting a score.

| Role | Work in the application |
|---|---|
| Evaluator | Set preferences, review assigned projects and submit scores. |
| Final-year project group | View the project-group dashboard and edit project details. |
| Administrator | View the administration dashboard and assign project locations. |
| Student | View the student dashboard. |

The [Laravel route definitions](routes/web.php) show how the application connects each role to its controllers. [Local setup](SETUP.md) covers the PHP, database, and frontend asset requirements.

The repository uses Laravel 10 with Blade, Vite for frontend assets, and MySQL for the documented local setup.
