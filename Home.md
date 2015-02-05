Google API example
------------------

### Install

`npm install googleapis`


### Code

```js
var google = require ('googleapis');
google.options ({ auth: 'API KEY' });
var youtube = google.youtube ('v3');

// Search Youtube -- callback is called on each found item
function search_youtube (query, callback) {
  youtube.search.list (
    {
      part: 'snippet',
      type: 'video',
      q: query,
      maxResults: 50,
      order: 'date',
      safeSearch: 'moderate',
      videoEmbeddable: true
    },
    function (err, res) {
      if (err) { return callback (err); }
      res.items.forEach (function (result) {
        var video = {
          id: result.id.videoId,
          urlShort: 'http://youtu.be/'+ result.id.videoId,
          urlLong: 'http://www.youtube.com/watch?v='+ result.id.videoId,
          published: result.snippet.publishedAt,
          title: result.snippet.title || '',
          description: result.snippet.description || '',
          images: result.snippet.thumbnails,
          channelTitle: result.snippet.channelTitle,
          channelId: result.snippet.channelId,
          live: result.snippet.liveBroadcastContent || ''
        };

        youtube.videos.list (
          {
            part: 'contentDetails',
            id: video.id
          },
          function (err2, data) {
            if (err2) { return callback (err2); }
            if (data.items.length >= 1) {
              data.items[0].contentDetails.duration.replace (/PT(\d+)M(\d+)S/, function (t, m, s) {
                video.duration = (parseInt (m) *60) + parseInt (s);
              });
              video.definition = data.items[0].contentDetails.definition;
              callback (null, video);
            }
          }
        );
      });
    }
  );
}
```

#### Output

```js
search_youtube ('running cheetah slowmotion', console.log)
```

```js
{ id: '-VdJBl9eUhk',
  urlShort: 'http://youtu.be/-VdJBl9eUhk',
  urlLong: 'http://www.youtube.com/watch?v=-VdJBl9eUhk',
  published: '2014-05-30T20:57:58.000Z',
  title: 'Cheetah Running Slow Motion',
  description: 'A cheetah runs about 70 mph and I tried to capture it on video, but it was too fast! So I decided to slow motion the cheetah running haha.',
  images: 
   { default: { url: 'https://i.ytimg.com/vi/-VdJBl9eUhk/default.jpg' },
     medium: { url: 'https://i.ytimg.com/vi/-VdJBl9eUhk/mqdefault.jpg' },
     high: { url: 'https://i.ytimg.com/vi/-VdJBl9eUhk/hqdefault.jpg' } },
  channelTitle: '',
  channelId: 'UCHzFbDmySR0JcR9iBfqsoxw',
  live: 'none',
  definition: 'hd' }
```
