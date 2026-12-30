<div align="center">

# SkillTrack

**See where a student stands, where their grades are heading, and what to study next.**

An academic dashboard for students and educators, with a grade forecasting service behind it.

![Laravel](https://img.shields.io/badge/Laravel_11-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![Inertia](https://img.shields.io/badge/Inertia.js-9553E9?logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwindcss&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

<img src="docs/images/tour.gif" alt="Tour of SkillTrack: KPI dashboard, KPI selection, grade forecast, recommendation and educator view" width="850">

</div>

I designed and built SkillTrack on my own, from wireframes to working app, during my summer 2024 internship at **CRMN Sousse** (Full Stack & Data Developer).

## The student's side

### 1. Choose what to measure

Each student picks the KPIs that matter to them, course by course: success rate, progress, satisfaction, participation, late submissions and more.

<img src="docs/images/kpis.png" alt="KPI selection page with a checklist of indicators for the AI course" width="750">

### 2. Read it at a glance

The dashboard turns those choices into charts and lists the upcoming exams, assignments and projects.

<img src="docs/images/dashboard.png" alt="Student dashboard with six KPI charts" width="750">

### 3. See what comes next

Pick a course, and SkillTrack forecasts the next five grades from the student's own history.

<img src="docs/images/prediction.png" alt="Line chart of past grades followed by the forecast for the next five exams" width="750">

### 4. Get a direction

SkillTrack compares the forecasts across all courses and recommends the path with the strongest outlook. From the same page, students can ask for a catch-up course.

<img src="docs/images/recommendation.png" alt="Recommendation page suggesting a study path in AI" width="750">

## The educator's side

Educators pick a course and see their active students, each with a level from *Poor* to *Very Good* based on their average grade. They also see how satisfied students are with the course, and accept or decline catch-up requests. Students are notified of the answer on their dashboard.

<img src="docs/images/educator.png" alt="Educator view with student cards, performance levels and course satisfaction" width="750">

## From wireframe to working app

| My wireframe | The final page |
|:---:|:---:|
| <img src="docs/images/wireframe-dashboard.png" alt="Wireframe of the student dashboard" width="400"> | <img src="docs/images/dashboard.png" alt="Final student dashboard" width="400"> |
| <img src="docs/images/wireframe-educator.png" alt="Wireframe of the educator page" width="400"> | <img src="docs/images/educator.png" alt="Final educator page" width="400"> |

## How it works

```mermaid
flowchart LR
    U([Student or educator]) --> R[React pages]
    R <-->|Inertia| L[Laravel app]
    L <--> D[(MySQL)]
    R -->|grade history| F[Flask forecasting service]
    L -->|grade history per course| F
    F -->|next 5 grades| R
    F -->|next 5 grades| L
```

**Forecasting.** The Flask service exposes one endpoint, `POST /predict`. It takes a student's dated grades for a course, fits an ARIMA(1,1,0) model on them, and returns the next five values with 95% confidence intervals.

**Recommending.** Laravel requests a forecast for every course the student has grades in, averages each one, and recommends the course with the highest average.

**Why two services?** Python has the time-series tools, and Laravel handles accounts, data and pages. Keeping them apart means the model can change without touching the web app.

## Run it locally

You need PHP 8.2+, Composer, Node.js, Python 3 and MySQL.

**1. Install**

```bash
git clone https://github.com/SkanderJaouadi/SkillTrack.git
cd SkillTrack
composer install
npm install
pip install flask flask-cors pandas statsmodels
cp .env.example .env
php artisan key:generate
```

**2. Create the database**

Create an empty MySQL database named `skilltrack`, check the `DB_*` values in `.env`, then run:

```bash
php artisan migrate --path=database/migrations/2024_08_05_124210_create_etudiants_table.php --path=database/migrations/2024_08_17_154712_create_educators_table.php
php artisan migrate
```

**3. Start it**, with one terminal for each command

```bash
php artisan serve
npm run dev
python server_python/App.py
```

Open <http://localhost:8000>.

<details>
<summary><b>Add demo data and accounts</b></summary>

<br>

Run the seeders. The first one runs three times to create 15 students.

```bash
php artisan db:seed --class=EtudiantsSeeder
php artisan db:seed --class=EtudiantsSeeder
php artisan db:seed --class=EtudiantsSeeder
php artisan db:seed --class=CoursSeeder
php artisan db:seed --class=EducatorsSeeder
php artisan db:seed --class=KPIsSeeder
php artisan db:seed --class=CourDetailsSeeder
php artisan db:seed --class=InscriptionsSeeder
php artisan db:seed --class=AbsencesSeeder
php artisan db:seed --class=EvaluationsSeeder
php artisan db:seed --class=PerformancesSeeder
```

Then open `php artisan tinker` and paste this to create two accounts and 12 weeks of grades:

```php
use App\Models\User;
User::create(['name' => 'Demo Student', 'email' => 'student@demo.test', 'password' => 'skilltrack-demo', 'role' => 'Etudiant', 'etudiant_id' => 1]);
User::create(['name' => 'Demo Educator', 'email' => 'educator@demo.test', 'password' => 'skilltrack-demo', 'role' => 'Enseignant', 'educator_id' => 1]);
$row = (array) DB::table('cour_details')->first();
foreach (range(1, 6) as $course) foreach (range(12, 1) as $week) DB::table('cour_details')->insert(['id' => null, 'etudiant_id' => 1, 'cour_id' => $course, 'grade' => rand(100, 180) / 10, 'created_at' => now()->subWeeks($week)] + $row);
```

</details>

## Author

**Skander Jaouadi**, Computer Systems Engineering graduate (ISSAT Sousse), focused on AI and machine learning.
[GitHub](https://github.com/SkanderJaouadi)

<sub>The students shown in the screenshots are generated demo data.</sub>
