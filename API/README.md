# REST API Interaction

This exercise uses the public JSONPlaceholder REST API endpoint:
`https://jsonplaceholder.typicode.com/posts?_limit=5`

## Run
```bash
python API/fetch_posts.py
```

The script sends an HTTP GET request, checks the response through the HTTP status, parses JSON, prints the number of records, and saves the response to `api_response.json`.

The included JSON file is starter sample data. Run the script with internet access to replace it with a live API response. Do not claim the sample file is a live response until you have run the script.
