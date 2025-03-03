- Datum/Uhrzeit und Dateiendung werden automatisch angefügt. Im Feld Dateinamen muss daher nur eingegeben werden, was davor stehen soll.

- Für Videostreams ist ts als Dateityp zu bevorzugen.

- Für AAC-Streams ist als Dateityp mp4 zu wählen (für Streamripper nicht relevant).

- Streamripper benötigt keinen Dateityp (es ist egal, was ausgewählt ist).

- ffmpeg wählt bei HLS-Streams automatisch einen Videostream (normalerweise höchste Auflösung) und einen Audiostream (der mit den meisten Kanälen, sonst vermutlich den ersten). Alle anderen enthaltenen Streams werden nicht aufgezeichnet.

- ffmpeg-all nimmt alle im HLS-Stream enthaltenen Streams auf (Video- und Audio). Dadurch kann je nach Stream eine hohe Datenrate und damit Dateigröße entstehen. Zudem ist die CPU-Auslastung höher. Diese Option ist daher mit Bedacht zu verwenden.

- vlc nimmt bei HLS-Streams den Videostream mit der höchsten Auflösung und alle Audiostreams auf, ist aber nicht so zuverlässig. Für HLS-Streams oder generell Videostreams empfiehlt sich daher ffmpeg.

- mplayer kann zwar an sich Video, ist in AWAS aber nur für Audio vorgesehen.

- streamripper kann kein HTTPS und manche Einstellungen von Shoutcast- oder Icecast-Servern nicht korrekt verarbeiten.

- vlc kann keine passwortgeschützten Streams verarbeiten. Für die anderen Ripper müssen die Daten in der URL angegeben werden (http://Benutzer:Passwort@url.com).

- Werden in der Stream-URL Sonderzeichen wie ?, &, % oder = verwendet, kann es evtl. notwendig sein, die gesamte URL in Anführungszeichen ("") zu setzen.