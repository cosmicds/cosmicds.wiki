# CosmicDS database

This document provides an overview of how the database is structured. If/when this changes, we can make corresponding updates here.

The database is a MySQL database, and I've tried to keep the data normalized. The actual SQL schemas for these tables can be found in the `src/sql` folder (CosmicDS-wide data) and `src/stories/<story-name>/sql` (story-specific tables).

## Students

Info for each student is stored in this table. This includes an internal ID, their email, username, a hashed password, a verification code, and whether or not they're verified. There are columns for age, gender, IP address, and location that I retained from Aladin's structure, but we currently aren't making any use of. There are also timestamps for when the profile was created and when they last visited the website, as well as how many times they've visited the site. The app should probably increment this value as well. Finally, there's some additional data (`seed` and `team_member`) just for our internal testing use.

Note that when students make their accounts through the website, their passwords will be hashed. Currently all of the students have been directly inserted via the app itself, where I didn't want to deal with adding that in.


Sample row:

| id | verified | email | verification_code | username | password | institution | age | gender | ip | lat | lon | profile_created | visits | last_visit | last_visit_ip | seed | team_member |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 10 | 1 | dummy_student_10@dummy.school | verification_10 | dummy_student_10 | dummypass | Dummy | NULL | NULL | NULL | NULL | NULL | 2022-05-13 22:42:15 | 0 | 2022-05-13 22:42:15 | NULL | 1 | pat |

## Educators

Basically the same as students, but we use an email rather than a username for educators. This table is also missing the internal data that we used for creating seed students.

Sample row:

| id | verified | email | verification_code | first_name | last_name | password | institution | age | gender | ip | lat | lon | profile_created | visits | last_visit | last_visit_ip |
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
| 1 | 1 | jon@harvard.edu | 3hgffum2h0k0000000000 | Jon | Carifio | n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg= | Harvard | 33 | Male |  |  |  | 2022-04-05 18:49:29 | 244 | 2022-06-09 05:44:24 |  |

## Classes

Each class has a class ID, a name, the ID of the educator who created it, a timestamp for when it was created, a flag indicating whether the class has been activated, a classroom code for students to add the class, and a flag indicating whether or not it's asynchronous.

The educator ID is a foreign key associated with the ID field of the educator table.

Sample row:

| id | name | educator_id | created | active | code | asynchronous |
--- | --- | --- | --- | --- | --- | ---
| 15 | My Classroom | 1 | 2022-04-08 18:53:03 | 0 | ffd52e34-63e9-5264-b787-d7ba3de8b387 | 0 |

## Stories

Each story that we create (just the Hubble's Law one for now) will have an entry in the story table. Each story gets an ID, a name intended for internal use, and a "display name" for more outward-facing use

Sample row:

| id | name | display_name |
--- | --- | ---
| 1 | hubbles_law | Hubble's Law |

## Story States

* Each student's state for a given story is stored as a JSON object. Each entry consists of the student's ID, the story name, the story state, and when it was last updated. The student ID and story name are foreign keys into the student and story tables, respectively.

Sample row:

| student_id | story_name | story_state | last_modified |
--- | --- | --- | ---
| 1 | hubbles_law | {"name": "hubbles_law", "stages": {"0": {"steps": [{"title": "Introduction", "completed": false}], "title": "Introduction", "model_id": "IPY_MODEL_0c21488675714aff846cb927a007f624", "subtitle": "An introduction to Hubble's Law", "step_index": 0}, "1": {"steps": [{"title": "Collect galaxy data", "completed": true}, {"title": "Measure spectra", "completed": false}, {"title": "Reflect", "completed": false}, {"title": "Calculate velocities", "completed": false}], "title": "Collect Galaxy Data", "model_id": "IPY_MODEL_30e8aa7cf591435fabe8a3e4fc86ca77", "subtitle": "", "step_index": 1}, "2": {"steps": [{"title": "Measure distances", "completed": false}], "title": "Distance Measurements", "model_id": "IPY_MODEL_6a43e2c06723468685a0506fc43884f0", "subtitle": "", "step_index": 0}, "3": {"steps": [{"title": "My data", "completed": false}, {"title": "Class data", "completed": false}, {"title": "Galaxy Type", "completed": false}, {"title": "Professional Science Data", "completed": false}], "title": "Explore Data", "model_id": "IPY_MODEL_600a2ee829aa4d3ab443b96c03c92517", "subtitle": "", "step_index": 0}}, "class_id": null, "responses": {"dialog1": {"finished": true, "free_response": "I'm 90% confident about my answer."}}, "reset_flag": false, "step_index": 1, "stage_index": 2, "calculations": {"age_unit": "Gyr", "age_value": 1300000000, "hubble_value_fit_unit": "km / s / Mpc", "hubble_value_fit_value": 65, "hubble_value_guess_unit": "km / s / Mpc", "hubble_value_guess_value": 80}, "measurements": {"ang_size": 50, "galax_id": 123, "est_dist_unit": "lyr", "obs_wave_unit": "Angstrom", "velocity_unit": "km / s", "est_dist_value": 100, "obs_wave_value": 6863, "rest_wave_unit": "Angstrom", "velocity_value": 120, "rest_wave_value": 6563}, "student_user": null, "teacher_user": null, "step_complete": false, "validation_failure_counts": {"mc_q1": 2, "final_velocity": 3, "doppler_equation": 1}} | 2022-05-15 19:45:18 |

## Junction tables

To encode our many-many relations, I've used the standard SQL practice of creating junction tables. Basically, each entry consists of a pair of IDs, each of which is a foreign key into the appropriate table. Some of these also have timestamps indicating when the relation was created. The junction tables that we have in the database are:

* StudentsClasses: indicates which students are in which Classes
* ClassStories: indicates which classes are using which data stories

## Sessions

There's a sessions table that stores valid login sessions for our website. This table is automatically handled by the API server using the `connect-session-sequelize` package.


# Hubble-specific tables

## Galaxies

The list of available galaxies that we have is stored in a galaxy table. This table contains the basic galaxy info (name, RA, Dec, Z, galaxy type, element), as well as flags for us to keep track of which galaxies have bad tiles/spectra/etc.

Note that the spectra themselves are currently NOT stored in the database - they're in files included with the repository.

Sample row:

| # id | name | ra | decl | z | type | element | marked_bad | is_bad | spec_marked_bad | spec_is_bad | tileload_marked_bad | spec_is_good | spec_checked |
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
| 1 | spec-0270-51909-0481.fits | 152.824 | 0.442397 | 0.01202 | Sp | H-α | 0 | 0 | 0 | 0 | 0 | 1 | 1 |


## Hubble measurements

Each measurement that a student makes gets its own entry in this table. Along with the values and units for each piece of the measurement, each row contains the student and galaxy IDs as foreign keys into their tables.

Sample row:

| student_id | galaxy_id | rest_wave_value | rest_wave_unit | obs_wave_value | obs_wave_unit | velocity_value | velocity_unit | ang_size_value | ang_size_unit | est_dist_value | est_dist_unit | last_modified |
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
| 1 | 886 | 5172 | angstrom | 5306 | angstrom | 7772 | km / s |  | arcsecond |  | Mpc | 2022-05-15 17:02:13 |

## Summary tables

The database has two tables for storing summary data for students and classes. Each entry has the H0 and age values for each student/class, as well as the corresponding ID, which is a foreign key into the student/class table.


## Junction tables

We currently have two Hubble-specific junction tables that encode which classes have been "merged" for the stage 3 data display. One table handles these relations for synchronous classes, and another for asynchronous classes (for asynchronous classes, each entry needs a student ID as well, since the class used is potentially different for each student in the class)

