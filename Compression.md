# 📦 Compression Formats

By compressing files in Node and Express, you decrease the amount of downloadable data being sent through or from a website or app. 

With each HTTP request or response, browsers can add extra information about the assets. With the request header, you’ll see this extra information, but also the accept-encoding option which lets you see what encoding or compression formats are supported and used.

You have multiple types of compression encoders, examples of them are:
* Deflate - not commonly used
* Gzip - most used compression format, based on Deflate
* Brotli - a newer compression format that further improves compression ratios and works with most latest browsers.

## GZIP compression

By GZIP compression, you help the user experience by improving the app performance and making it faster, as the file loading sizes aren’t as heavy to send through the network. It can reduce files like Javascript, CSS and HTML by up to 90%.

This compression format can be used as middleware or proxy, but since we're using middleware in our RaveMatch music app, we will use it alongside express and by installing the npm package `compression`.


## HTTP 304 Not Modified and 200 OK

In order to see the content encoding, content-type and content-length (file size in bytes) option in the browser, you’ll have to get a 200 OK HTTP request to see it. We will use the Explore page for example:

***

<img width="1440" alt="HTTP304-notcompressed" src="https://user-images.githubusercontent.com/65594330/230449189-3a7ae771-e425-46c9-b387-13fc9f62640c.png">

***

If a 304 Not Modified is shown, it means that the browser is replaying the last response or request it’s received from cache, without data transmission taking place. Data is still being sent, but because this data is basically the same throughout, the browser does not give us a 200 OK, it gives us a 304 Not Modified instead.

To disable this, we add `app.disable('etag');` in our server.js to clear the cache every time we send a HTTP response to the browser and to get the 200 OK response:


***


<img width="1440" alt="200OK-notcompressed" src="https://user-images.githubusercontent.com/65594330/230449211-0e176463-8a2b-4923-a178-7772980d9b4c.png">

***

As you can see in the content-length, the explore view is 5528b, or around 5,528kb in size. We will compress this using Gzip and the following code:

`const compression = require('compression');`

`app.use(compression());`

***

<img width="604" alt="Screenshot 2023-04-06 at 19 10 17" src="https://user-images.githubusercontent.com/65594330/230450311-c4decba4-0122-499d-b203-d1c3e6b7a32a.png">

<img width="604" alt="Screenshot 2023-04-06 at 19 10 29" src="https://user-images.githubusercontent.com/65594330/230450332-b78c552c-2e75-4484-85cd-fd58f958cbfe.png">

***

After compressing the view with gzip, it now weighs around 1,5kb:

***

<img width="1440" alt="200OK-gzipcompressed " src="https://user-images.githubusercontent.com/65594330/230450562-e890e9d0-6fa9-46ef-ba80-150d69151f56.png">

***

That’s about 27% of the original size, so we’ve reduced the file with almost 73% to get even faster responses and requests!

