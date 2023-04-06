## Audio players

The audio players make use of client-side JavaScript to enhance the user experience. For one, the JS allows users to actually play the songs they want to hear and see its progress in the form of a progress bar and a timer. Additionally, the JS checks to make sure only one audio is playing at a time. So if a user is listening to their best match, but decides they want to listen to their third-best match instead, they merely click the play-button and the current audio stops so that the second audio can play on its own.

### JS for one audio at a time
```js

// Initialize variables to keep track of currently playing audio
let currentlyPlaying = null;

// Get all the audio elements on the page
const audios = document.querySelectorAll('audio');

// Add event listeners to each audio element
audios.forEach((audio) => {
	audio.addEventListener('play', () => {
		// Pause the currently playing audio, if any is playing
		if (currentlyPlaying && currentlyPlaying !== audio) {
			currentlyPlaying.pause();
		}
		currentlyPlaying = audio;
	});
});

```

### JS for changing the icons for 'play' and 'pause'
```js
// Play button becomes pause button when clicked
const playButton = document.getElementById('play-knop');
const audio = document.getElementById('current-audio');

if (playButton) {
	// First step is checking if there's a play button on the page to avoid any errors
	playButton.addEventListener('click', () => {
		console.log('Knop geklikt');

		if (playButton.textContent === 'play_arrow') {
			playButton.textContent = 'pause';
			audio.play();
		} else {
			playButton.textContent = 'play_arrow';
			audio.pause();
		}
	});

	audio.addEventListener('play', () => {
		playButton.textContent = 'pause';
	});

	audio.addEventListener('pause', () => {
		playButton.textContent = 'play_arrow';
	});
}
```

### Song timer and progress bar function
```js
if (audio) {
	audio.addEventListener('timeupdate', () => {
		var currentTime = audio.currentTime;
		var minutes = Math.floor(currentTime / 60);
		var seconds = Math.floor(currentTime % 60);
		var timeDisplay = minutes + ':' + (seconds < 10 ? '0' : '') + seconds;
		const huidigeTijd = document.getElementById('huidige-tijd');
		const maxTijd = document.getElementById('max-tijd');

		huidigeTijd.textContent = timeDisplay;

		var duration = audio.duration;
		var minutesTotal = Math.floor(duration / 60);
		var secondsTotal = Math.floor(duration % 60);
		var timeDisplayTotal =
			minutesTotal + ':' + (secondsTotal < 10 ? '0' : '') + secondsTotal;

		maxTijd.textContent = timeDisplayTotal;

		const progressBar = document.querySelector('.progress-bar');
		if (progressBar) {
			const progressWidth = progressBar.offsetWidth;
			const progress = (currentTime / duration) * 100;

			// Update indicator positie
			const indicator = document.querySelector('.tijd-indicator');
			const indicatorPosition = (progressWidth * progress) / 100;
			indicator.style.left = `${indicatorPosition}px`;
		}
	});
}
```

If all of these were to fall away, users still have access to the Spotify link and can still view which songs they matched with. Therefore, the frontend JS is really merely to enhance the experience, but never vital for the 'experiencing' in itself.

## Following and Unfollowing

Users can follow and unfollow other users, to enhance this experience I created a confirm button. This pops up in a <dialog> when the user clicks the unfollow button, when the user clicks follow nothing happens.

When the dialog pops up the user has two options, 'cancel' or 'confirm'. 'Cancel' stops the action of unfollowing and makes the dialog disappear. 'Confirm' proceeds the action of unfollowing and makes the dialog disappear.

```js
// Get all the unfollow buttons
const unfollowButtons = document.querySelectorAll('form button');

// Loop through each button and add an event listener to display the dialog
unfollowButtons.forEach(button => {
	button.addEventListener('click', event => {
		event.preventDefault();
		// Get the form element containing the button that was clicked
		const form = event.currentTarget.parentNode;
		const profileId = form.dataset.profileId;
		const dialog = document.createElement('dialog');
		dialog.setAttribute('data-id', profileId);
		dialog.innerHTML = `
                    <form method="dialog">
                        <label>Are you sure you want to unfollow?</label>
                        <button type="button" id="cancelBtn" value="cancel">Cancel</button>
                        <button type="submit" id="confirmBtn" value="default">Confirm</button>
                    </form>
                `;
		document.body.appendChild(dialog);
		dialog.showModal();

		// Handle click event for confirm button
		const confirmBtn = dialog.querySelector('#confirmBtn');
		confirmBtn.addEventListener('click', event => {
			event.preventDefault();
			form.setAttribute('action', `/following/followlist/${profileId}`);
			form.submit();
		});

		// Handle click event for cancel button
		const cancelBtn = dialog.querySelector('#cancelBtn');
		cancelBtn.addEventListener('click', event => {
			event.preventDefault();
			dialog.close();
		});
	});
});

```