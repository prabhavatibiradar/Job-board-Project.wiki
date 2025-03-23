
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Job Board</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f8f9fa;
            color: #212529;
        }

        header {
            background-color: #007bff;
            color: #fff;
            padding: 1rem 2rem;
            text-align: center;
        }

        nav {
            display: flex;
            justify-content: center;
            gap: 1rem;
            padding: 1rem 0;
            background-color: #343a40;
            color: #fff;
        }

        nav a {
            color: #fff;
            text-decoration: none;
        }

        nav a:hover {
            text-decoration: underline;
        }

        .container {
            padding: 2rem;
            max-width: 1200px;
            margin: auto;
        }

        .job-listings {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
        }

        .job-card {
            background: #fff;
            padding: 1.5rem;
            border: 1px solid #ddd;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        .job-card h3 {
            margin-bottom: 0.5rem;
        }

        .job-card p {
            margin-bottom: 1rem;
        }

        .search-filter {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .search-filter input, .search-filter select {
            flex: 1;
            padding: 0.5rem;
            border: 1px solid #ddd;
            border-radius: 4px;
        }

        .apply-button {
            display: inline-block;
            padding: 0.5rem 1rem;
            color: #fff;
            background-color: #28a745;
            border: none;
            border-radius: 4px;
            text-decoration: none;
        }

        .apply-button:hover {
            background-color: #218838;
        }
    </style>
</head>
<body>
    <header>
        <h1>Job Board</h1>
    </header>
    <nav>
        <a href="#">Home</a>
        <a href="#">Job Listings</a>
        <a href="#">Login</a>
        <a href="#">Admin Panel</a>
    </nav>
    <div class="container">
        <div class="search-filter">
            <input type="text" placeholder="Search jobs...">
            <select>
                <option value="">All Categories</option>
                <option value="tech">Tech</option>
                <option value="healthcare">Healthcare</option>
                <option value="finance">Finance</option>
            </select>
            <select>
                <option value="">All Locations</option>
                <option value="new-york">New York</option>
                <option value="san-francisco">San Francisco</option>
                <option value="remote">Remote</option>
            </select>
        </div>

        <div class="job-listings">
            <div class="job-card">
                <h3>Frontend Developer</h3>
                <p>Location: San Francisco</p>
                <p>Category: Tech</p>
                <a href="#" class="apply-button">Apply Now</a>
            </div>

            <div class="job-card">
                <h3>Data Scientist</h3>
                <p>Location: Remote</p>
                <p>Category: Tech</p>
                <a href="#" class="apply-button">Apply Now</a>
            </div>

            <div class="job-card">
                <h3>Financial Analyst</h3>
                <p>Location: New York</p>
                <p>Category: Finance</p>
                <a href="#" class="apply-button">Apply Now</a>
            </div>
        </div>
    </div>
</body>
</html>
