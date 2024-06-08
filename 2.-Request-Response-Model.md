![Screenshot 2024-06-08 191210](https://github.com/Delowar-maker/node-basic-doc/assets/56905688/db189a86-921f-48e5-b42a-9ebb8d39fcf0)


# HTTP REQUEST METHOODS
1. GET()
1. DELETE()
1. POST()
1. OPTIONS()
1. HEAD()

Node.js এ response.writeHead() পদ্ধতি ক্লায়েন্টের কাছে একটি রেসপন্স হেডার পাঠাতে ব্যবহৃত হয়। এই পদ্ধতিটি response.end() বা রেসপন্স বডিতে কোনো ডেটা লেখার আগে কল করতে হবে।

```javaScript
const http = require('http');

const server = http.createServer((req, res) => {
    if (req.url === '/') {
        // Setting the status code, status message, and headers
        res.writeHead(200, { 'Content-Type': 'text/html' });
        // Writing response body
        res.write('<h1>this is the home page</h1>');
        // Ending the response
        res.end();
    } else if (req.url === '/about') {
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.write('<h1>this is the about page</h1>');
        res.end();
    }
});

server.listen(3000);

console.log('Server running on port 3000');
```







