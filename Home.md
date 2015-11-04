# 各種ブックマークレット

## Ameblo画像

    javascript:(function(){window.open(document.getElementById('imgEncircle').firstChild.getAttribute('src'),'_blank')}())

## Twitter動画

    javascript:(function(){var config=jQuery.parseJSON($('iframe').eq(0).contents().find('div#ExternalIframeContainer').attr('data-player-config')); window.location=config.playlist[0].source;})()
