<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fox News Top 10 Headlines</title>
    <style>
        body { font-family: Arial, sans-serif; }
        ul { list-style-type: none; padding: 0; }
        li { margin-bottom: 10px; }
        a { text-decoration: none; color: #0366d6; }
        a:hover { text-decoration: underline; }
    </style>
</head>
<body>
    <h1>Top 10 Fox News Headlines</h1>
    <p>This page fetches and displays the latest top 10 headlines from Fox News RSS feed. It updates every 5 minutes.</p>
    <div id="news-list">
        <!-- Headlines will be loaded here -->
    </div>

    <script>
        function fetchFoxNews() {
            const rssUrl = 'https://feeds.foxnews.com/foxnews/latest'; // Fox News latest headlines RSS feed
            // Note: If CORS issues occur, prepend a proxy like 'https://cors-anywhere.herokuapp.com/' to the rssUrl.
            // You may need to visit https://cors-anywhere.herokuapp.com/ first to enable it temporarily.

            fetch(rssUrl)
                .then(response => {
                    if (!response.ok) {
                        throw new Error('Network response was not ok');
                    }
                    return response.text();
                })
                .then(str => {
                    const parser = new DOMParser();
                    const xml = parser.parseFromString(str, 'application/xml');
                    const items = xml.querySelectorAll('item');
                    let html = '<ul>';
                    for (let i = 0; i < Math.min(10, items.length); i++) {
                        const item = items[i];
                        const title = item.querySelector('title').textContent;
                        const link = item.querySelector('link').textContent;
                        html += `<li><a href="${link}" target="_blank">${title}</a></li>`;
                    }
                    html += '</ul>';
                    document.getElementById('news-list').innerHTML = html;
                })
                .catch(error => {
                    console.error('Error fetching RSS:', error);
                    document.getElementById('news-list').innerHTML = '<p>Error loading news. Please try again later or check console for details.</p>';
                });
        }

        // Initial fetch
        fetchFoxNews();

        // Update every 5 minutes (300,000 ms)
        setInterval(fetchFoxNews, 300000);
    </script>
</body>
</html>
