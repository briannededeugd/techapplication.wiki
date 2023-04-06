## Material Icons API

For Brianne's matching feature, she opted to make use of Google's web API 'material icons'. Material Icons allows a programmer to use a set of pre-defined icons by linking the source to the API once, and then using the class material-icons to call on an icon from its library.

In RaveMatch, the icons from the Material Icons library are used as buttons. For example, they're used on the 'results' page, where there are play buttons and a queue button that links to the 'liking' page (Bryan's feature). See below how such an icon is incorporated in the matching result EJS file.

```ejs

<head>
	<meta charset='UTF-8' />
	<meta http-equiv='X-UA-Compatible' content='IE=edge' />
	<meta name='viewport' content='width=device-width, initial-scale=1.0' />
	<title>Document</title>
	<link
		rel='stylesheet'
		href='https://fonts.googleapis.com/icon?family=Material+Icons' />
	<%- include('../partials/head'); %>
</head>
```

To then use the icons from the API, we simply use the `<i>` tag and the material-icons class. In the example below, the name of the icon targeted is defined as the `<i>` element's textContent.

```ejs
<section class='controls'>
	<a href='<%= spotifylink %>'>
	        <img src='/images/spotifylogo.png' id='spotify' />
	</a>

        <i id='play-knop' class='material-icons'>play_arrow</i>

	<a href='/liking'>
		<i class='material-icons'>queue_music</i>
	</a>
</section>
```