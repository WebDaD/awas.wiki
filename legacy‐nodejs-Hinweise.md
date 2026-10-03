- Datum/Uhrzeit und Dateiendung werden im Dateinamen automatisch angefügt. Im Feld Dateinamen muss daher nur eingegeben werden, was vor dem Datum stehen soll. Es dürfen keine Sonderzeichen oder Leerzeichen verwendet werden.

- Für Videostreams ist ts als Dateityp zu bevorzugen.

- Für AAC-Streams ist als Dateityp ts oder mp4 zu wählen (Empfehlung: ts).

- streamripper benötigt keinen Dateityp (es ist egal, was ausgewählt ist).

- yt-dlp lädt bei HLS-Streams mit "Rückspulmöglichkeit" die gesamte auf dem Server verfügbare Zeit herunter und stoppt dann (keine Aufnahme des Livestreams!). yt-dlp für HLS-Livestreams ist nur mit yt-dlp-ffmpeg möglich.

- ffmpeg wählt bei HLS-Streams automatisch einen Videostream (normalerweise höchste Auflösung) und einen Audiostream (der mit den meisten Kanälen, sonst vermutlich den ersten). Alle anderen enthaltenen Streams werden nicht aufgezeichnet.

- ffmpeg-all nimmt alle im HLS-Stream enthaltenen Streams auf (Video und Audio). Dadurch kann je nach Stream eine hohe Datenrate und damit Dateigröße entstehen. Diese Option ist daher mit Bedacht zu verwenden.

- vlc nimmt bei HLS-Streams den Videostream mit der höchsten Auflösung und eine Auswahl von Audiostreams auf.

- streamlink nimmt bei HLS-Streams den Stream mit der höchsten Qualitätsstufe auf.

- mplayer kann zwar an sich Video, ist in AWAS aber nur für Audio vorgesehen.

- streamripper kann kein HTTPS und kann manche Einstellungen von Shoutcast- oder Icecast-Servern nicht korrekt verarbeiten. streamripper ist durch seine Zuverlässigkeit zwar erste Wahl für normale Audiostreams, sollte aber immer zuvor mit einer kurzen Aufnahme ausprobiert werden.

- vlc, streamlink und yt-dlp können keine passwortgeschützten Streams verarbeiten. Für die anderen Ripper müssen die Daten in der URL angegeben werden (http://Benutzer:Passwort@beispiel.de).

- Werden in der Stream-URL Sonderzeichen wie ?, &, % oder = verwendet, kann es evtl. notwendig sein, die gesamte URL in Anführungszeichen zu setzen ("http://www.beispiel.de/?stream-adresse%mit-sonderzeichen").