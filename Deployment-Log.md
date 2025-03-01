## 2.28.25

**ORIGINAL BUILD COMMAND**:

npm install --prefix react-app && npm run build --prefix react-app && pip install -r requirements.txt && pip install psycopg2 && flask db upgrade && flask seed all

**UPDATED BUILD COMMAND (to reflect react-vite directory instead of react-app)**:

npm install --prefix react-vite && npm run build --prefix react-vite && pip install -r requirements.txt && pip install psycopg2 && flask db upgrade && flask seed all

* **Fixed linter issue caused by useEffect called within conditional statement in SignupFormPage.jsx. Moved conditional to below useEffect to eliminate linter warning**

After build command update, build was successful and no DB issues. Models, migrations, and seeders complete and applied for users, posts, communities, and comments. NOTE that deployment process still hangs, so deployment never completes. But build is successful, indicating no DB issues currently. **flask db upgrade and seed commands were successful✅**

* **Added community_members join table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added follows table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Updated Posts seeder data to include community_ids. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added post_likes table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

* **Added comment_likes table, including model/migration/seeder. Pushed to production, Flask db upgrade and seed commands were successful✅**

All database tables complete. DB migrated and seeded successfully in local and production environments.