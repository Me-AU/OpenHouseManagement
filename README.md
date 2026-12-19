# NUST SEECS Open House · Assigning and evaluating student projects

<a name="open-house-management-platform"></a>

My team and I built a Laravel application for final-year project reviews at NUST SEECS Open House. Evaluators could list the projects they preferred, check their assignments and score each project. Project groups could update their own details through a separate Blade dashboard.

To follow an evaluation, start with the [preference form](resources/views/evaluator/preferences.blade.php). An evaluator records preferences there, checks the [assigned projects](resources/views/evaluator/assigned_projects.blade.php) and submits a score for a specific project. The [application routes](routes/web.php) separate these actions from edits to the project itself.

| Role | Work in the application |
|---|---|
| Evaluator | Set preferences, review assigned projects and submit scores. |
| Final-year project group | View the project-group dashboard and edit project details. |
| Administrator | View the administration dashboard and assign project locations. |
| Student | View the student dashboard. |

The [Laravel route definitions](routes/web.php) connect each role to its controllers. For example, `EvaluatorController` handles score submissions and `FYPGroupController` handles project edits. [Local setup](SETUP.md) covers PHP, database and frontend asset requirements.

The repository uses Laravel 10 with Blade, Vite for frontend assets, and MySQL for the documented local setup.
