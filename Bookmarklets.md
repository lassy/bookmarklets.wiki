## Ameblo画像

    javascript:(function(){window.open(document.getElementById('imgEncircle').firstChild.getAttribute('src'), '_blank')}())

## Twitter動画

    javascript:(function(){video_url = JSON.parse($("iframe[id^='player_tweet_']").first().contents().find('div#playerContainer').attr('data-config')).video_url; alert('ffmpeg -i "' + video_url + '" -vcodec copy -acodec copy -bsf:a aac_adtstoasc ' + video_url.substring(video_url.lastIndexOf('/') + 1, video_url.lastIndexOf('.m3u8')) + '.mp4');}())

## LoGiRL画像

    javascript:(function(){window.open(document.getElementsByClassName('gallery-item-content')[0].getElementsByTagName('img')[0].getAttribute('src'), '_blank')}())

## ナタリー画像

    javascript:(function(){window.open(document.getElementsByClassName('NA_figure')[0].firstChild.firstChild.getAttribute('src'), '_blank')}())