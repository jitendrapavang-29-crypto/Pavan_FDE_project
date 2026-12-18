# ETL Pipeline Through Web Scraping and API Calling

[Open the project notebook in Google Colab](https://colab.research.google.com/github/jitendrapavang-29-crypto/Pavan_FDE_project/blob/main/250200329_Pavan_Sec2_FDE_project.ipynb)

The notebook reuses Python code for CarDekho, BikeHire Chennai, Secondhand Bazaar, Flipkart Books and current weather from RapidAPI (`weather-api167.p.rapidapi.com`). Each task includes extraction, two or more transformations, an append-only Supabase load and a query to verify the stored rows.

## Run the notebook

1. In Colab Secrets enable `DATABASE` (Supabase database password), `DATABASE_USER` (session pooler username), `DATABASE_HOST` (session pooler host, without the port) and `RAPIDAPI_KEY` (Current Weather API). The database connection uses SSL and port 5432. Keep all values private.
2. Choose **Runtime → Run all**. This makes ten weather API requests and writes to the selected Supabase database. The web loaders skip rows already present. Each weather extraction creates a new timestamped table to preserve previous batches and verifies the current batch.
3. Review the five verified tables and the row counts. The initial HTML previews come from saved assignment outputs. Current results depend on the live websites and API.
4. For the presentation export, supply the 20-page project PDF when Colab prompts you. The notebook downloads the refreshed PDF after verification. Save the notebook with outputs using **File → Download → Download .ipynb**.

The final cell is only for refreshing the presentation. The database checks run independently before it.
