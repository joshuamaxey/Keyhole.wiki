## 2.28.25

**ORIGINAL BUILD COMMAND**:

npm install --prefix react-app && npm run build --prefix react-app && pip install -r requirements.txt && pip install psycopg2 && flask db upgrade && flask seed all

**UPDATED BUILD COMMAND (to reflect react-vite directory instead of react-app)**:

npm install --prefix react-vite && npm run build --prefix react-vite && pip install -r requirements.txt && pip install psycopg2 && flask db upgrade && flask seed all

* **Fixed linter issue caused by useEffect called within conditional statement in SignupFormPage.jsx. Moved conditional to below useEffect to eliminate linter warning**

**DROP SCHEMA PSQL COMMAND**:

* DROP SCHEMA keyhole_schema CASCADE

After build command update, build was successful and no DB issues. Models, migrations, and seeders complete and applied for users, posts, communities, and comments. NOTE that deployment process still hangs, so deployment never completes. But build is successful, indicating no DB issues currently. **flask db upgrade and seed commands were successful✅**

* **Added community_members join table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added follows table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Updated Posts seeder data to include community_ids. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added post_likes table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added comment_likes table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

All database tables complete. DB migrated and seeded successfully in local and production environments.

## 3.2.25

Completed all auth routes and tested successfully in local environment using PostMan. Pushed to production. Build is successful on Render.com in local environment, and db is still upgraded and seeded correctly. **But right now the deployment still hangs after build is successful, so the app never actually deploys. Until this is fixed, we can't test any of our backend routes in the production environment. I've done some research and it appears that this issue can be caused by the Country that a service is located in, or could be related to an issue on Render's side (https://community.render.com/t/web-service-deployment-is-stuck-on-build-successful/22884) A support ticket has been submitted to Render.com and I've posted a question in the Lecture Questions channel of App Academy's Discord server.**

## 3.3.25

* **Completed backend routes and tested in local environment using PostMan including error-handling. Pushed to production.** ✅

* **Removed --view prefix from vite build command in react-vite/package.json. This issue fixed the hanging deployment. Build, migrating, and seeding is now successful on Render.com** ✅

❗With build successful and no longer hanging, PostgreSQL errors are now preventing successful deployment❗

* **Updated create_users_table migration to include created_at and updated_at columns as TIMESTAMPs instead of INTEGERs** ✅

* **Refactored incorrect undo_comments() function in comments seeder** ✅

* **Added 'add_prefix_for_prod' prefix to foreign keys in all model files** ✅

## 3.6.25

Deployment successful