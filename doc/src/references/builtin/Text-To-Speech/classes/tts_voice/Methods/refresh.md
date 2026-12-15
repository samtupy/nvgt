# refresh
Refreshes the list of TTS voices installed on the system this object knows about.

`bool tts_voice::refresh();`

## Returns:
bool: true if the list was successfully refreshed, false otherwise.

## Remarks:
A tts_voice object builds its list of voices when it is created, and that list, including the index of each voice, stays the same until this method is called. Voices installed or removed while your program is running will not appear or disappear until then. After a refresh, the current voice is selected again by name if it is still installed. If it has been uninstalled, the voice the system speech engine is currently using is selected instead, or failing that, the first available voice. Other voice indices may also have changed, so look voices up again with list_voices or get_voice_name rather than reusing indices from before the refresh, and check the voice property if your program needs to know whether its chosen voice survived.
