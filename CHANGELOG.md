# SyncStream 2.0 - Releases

## v2.3.43 - 2026-12-30

- Includes everything in 2.3.42
- Film controls: ONE volume button. The opened volume control no longer brings a second speaker button with it - it shows minus, the level bar, plus and the percentage only
- Film controls: the one speaker button does both - the first tap opens the level, a tap on it while the level is open mutes / unmutes the film (the button shows the crossed speaker). The level closes by itself 4 seconds after the last touch, or on a touch anywhere else
- Film controls: the level bar is longer (it takes the room of the removed button); a wall film's mute shows on the button at once

## v2.3.42 - 2026-12-17

- Includes everything in 2.3.41
- RFID app switch: a tag laid down again in the moment SyncStream comes back (as it opens out of black) is taken at once - in 2.3.41 it was missed and that tag was then ignored until SyncStream was restarted
- RFID app switch: a tag lifted in the last moment before the software appears no longer shows the software for a blink; and a fault in the hand-over can never leave the table black or without touch - the software is closed and SyncStream is put back
- RFID app switch: while the other software is on the table, SyncStream idles at its usual pace (about 60 steps a second) - in 2.3.41 it ran flat out on one processor core beside the software it had handed the table to

## v2.3.41 - 2026-12-17

- Includes everything in 2.3.40
- RFID app switch: a tag can open another software. While the tag lies on the reader the table closes into black, the software starts and is shown over the whole screen at the screen's own resolution; lifting the tag closes it and SyncStream comes back on its home page. The software is taken from the RFID Apps folder beside SyncStream.exe (a shortcut, a program, or the software's whole folder)
- RFID tags: tag 49007c680b opens MAP2VIZ HOST; no tag opens the WEBGL FLUID any more (the fluid page itself stays in the dashboard)

## v2.3.40 - 2026-12-16

- Includes everything in 2.3.39
- Film controls follow the film to the wall: a video swiped onto the wall keeps its control bar on the table (play/pause, seek, volume, loop), driving the film on the wall. The bar goes by itself once that film has left the wall (closed or replaced there, or cleared), so it never stays over the carousel
- BACK on the table takes the walls back too: whatever was swiped onto the walls is cleared from them as the table steps back one place, the same as the wall's own BACK key

## v2.3.39 - 2026-12-15

- Includes everything in 2.3.38
- SVEISA links open the brand's Dashboard: once logged in, the page goes straight to the page of its link (the site's own start page after a login was Displays) - on the table and on the walls
- SVEISA login kept on the table and the walls: the table hands the walls its whole login (the site's own logged-in mark as well as its cookies), so the wall's copy is logged in too and does not fall back to the login screen; changing a link's page inside SVEISA keeps the same kept login
- Wall map pictures: a SVEISA page is pictured once it is logged in and has drawn (never its login screen), and its tile on the wall map shows the picture straight away

## v2.3.38 - 2026-12-15

- Includes everything in 2.3.37
- Page in the middle of the dashboard: the dark veil behind it could sit IN FRONT of the page instead of behind it, so a finger on the keyboard key, the X, the full-screen key or the page itself landed on the veil and did nothing. The veil now always sits behind the page
- Login boxes, like a tablet: touching the e-mail or password box puts the cursor in it and the keyboard rises; a touch on the page outside the boxes takes the cursor out and the keyboard goes down by itself (on the pages kept logged in, such as SVEISA). A keyboard opened with the keyboard key stays until it is folded
- Film controls: they show only while a video is open on the table. When the video is closed or sent to a wall, the control bar goes too, instead of staying over the carousel (the wall film is no longer paused or turned up from the table after it has been sent)

## v2.3.37 - 2026-12-15

- Includes everything in 2.3.36
- Dashboard 2X5: a tap on a thumbnail brings the page to the middle again, and from there it is swiped to a wall like a picture from the carousel - up for the front wall, right for the right wall. As it goes it flies off toward that wall and leaves the middle; its tile springs up on the wall map. The swipe-up straight from the thumbnail row is gone. Tapping a second thumbnail while one is in the middle sets the first down as a card on the table, as before
- Dashboard wall map: no more drag and drop of the tiles - a finger moving a little on a tile no longer lifts it, which is what swallowed most double taps. A double tap on a page's tile now opens it in the middle at its normal size (the first tap gives the tile a short glow); double tap the page for full screen and again to come back. Taps are read from the finger's presses, with room for a finger that wanders a little on the glass
- Keyboard: touching the e-mail or password box of a login page (SVEISA) now raises the keyboard by itself - the browser never reported those two kinds of box, so the table asks the page which box has the focus. The keyboard has @ and . on its first row
- Keyboard key: still next to the X, but now well clear of it with a finger-sized touch area (it sat 6 units from the X before, and a press often closed the page). It glows while the keyboard is up. A touch that just misses the page or its keys no longer closes the middle view; a tap well beside it still does
- Double tap on the page in the middle: more room in time and distance for a real finger on the 4K glass
- Dashboard DYNAMIC: the PRESET 1-5 keys on the left no longer show - they appear only after PRESET is chosen

## v2.3.36 - 2026-12-14

- Includes everything in 2.3.35
- Wall film no longer switches off while the sound is turned down. Cause: three quick presses on the volume key were taken for the table's three-tap 'clear the walls' gesture (it only ignored real buttons). Now a press on a card, its film controls, the volume level, a strip, the dashboard, a page or the keyboard never counts; three taps on bare glass still clear the walls. The same fault emptied both walls when the dashboard's wall map was tapped quickly
- Dashboard 2X5: a tap on a thumbnail does nothing; a swipe UP from the thumbnail row throws the page straight to the next free tile on a wall - no page in the middle first. The lifted thumbnail follows the finger, the wall it points at lights on the map, and it flies into that wall as the page lands. Swiped towards the right part of the map it goes to the right wall
- Dashboard: double tap a page on the wall map (DYNAMIC or PRESET) and it opens in a small screen in the middle of the table, live and in step with that wall - what you do on it happens on the wall too, and back. A single tap opens nothing. Double tap the page for full screen (double tap again to come back); the X or a tap beside it closes it, and the page stays on the wall
- Keyboard: the table has its own on-screen keyboard. It rises by itself when a text box on a page is touched and stays up while you move between boxes (name, then password); the keyboard key next to the X opens or folds it any time, and it folds with its HIDE key, when the page is closed, or when the page moves on after LOG IN. Letters, capitals, numbers, symbols for passwords, TAB, ENTER, arrows and a held delete; the page moves up above it while typing
- Typing reaches the wall: everything typed on the table's small screen - a login page too - is typed on the wall's copy at the same moment, and pressing LOG IN on the table presses it on the wall. Every key is numbered: the wall types each one exactly once and in the order typed, never twice or three times. Keys now reach both pages one at a time in a real keyboard's order (a fast typist could lose a letter after a delete before). The keys go straight to the walls PC, never to the whole network
- One login for table and walls: log in to a SVEISA brand once on the table (double tap it on the wall map, type the login, press LOG IN). The wall's copy logs in with it at the same time; if it did not, a few seconds later the table hands its login to the wall's copy, which reloads logged in. Both keep the login through restarts, and each of the 10 brands keeps its own login

## v2.3.35 - 2026-12-14

- Includes everything in 2.3.34
- Home: the text lines on the right (IDEAS / TECHNOLOGY / PEOPLE / EXPERIENCES and A BRIGHTER / TOMORROW / THROUGH / EXPERIENCES) now all start on one line, and the motto block stands under the word block. Cause: the letter spacing was also put after each line break, so every line after the first started two spaces in; now each line is spaced on its own (the left title's CENTRE now also starts under OUR EXPERIENCE)
- Home carousel: the scroll follows the finger from the first touch (no dead zone, no lag), a flick carries on smoothly with its own speed and settles on the nearest card without stopping half-way; the ends give a soft rubber stretch
- Page media strip (pictures, films, PDFs): a swipe never opens an item any more, and the first tap after a swipe opens it at once; the strip moves exactly under the finger from the first touch and coasts with the swipe's real speed. The push of a thumbnail to the walls is unchanged
- Volume: one volume control only, inside the film controls. The speaker key opens the level in the control bar itself (mute, minus, the level bar, plus and the percentage) in place of the time bar, so nothing covers the film controls; it folds back by itself after 4 s or on a touch elsewhere. The task bar's separate volume key is gone
- Dashboard: the 1X2 layout is removed - 2X5 and 1X1 stand centred
- Dashboard 2X5: PRESET now starts a blank board, and the thumbnail rack shows on DYNAMIC only. PRESET 1-5 stand on the left of the wall map, all five in the same font with fixed labels: a tap puts that preset's ten pages up (five across each row of the two walls); holding a PRESET key for 3 s saves the board as it stands into that preset (a bar fills along the key, then the key flashes and stays lit). Every preset can be overwritten; an empty board is never saved. Pages can still be taken off with their X, and swapped: drag a tile on the wall map onto another tile, on the same wall or across
- Presets are kept in the CMS (new table syncstream_dashboard_presets, shown read-only on the console's Webpages page) and on the table, so they work offline; PRESET 1 = the ten SVEISA brand dashboards in order, PRESET 2 = the ten websites of the old preset
- Walls: an empty tile of the 2X5 board is blank - no more 'SLOT nn - ASSIGN IN THE CMS' words
- Websites kept logged in: the ten SVEISA brand dashboards (CHARLOTTE TILBURY, FOOTLOCKER, NEW BALANCE, JOLLIBEE, MAC, TOMFORD, JOMALONE, SIZZLIN STEAK, CLINIQUE, ESTEE LAUDER) are on the webpage list, each with its own remembered login on the table and on the walls (console: Keep login). Log each brand in once from the table while its page is live on a wall: what is typed on the table's copy is typed on the wall's copy too (sent to the walls' PC only). No password is stored in the CMS or in the program. All other websites stay private as before

## v2.3.34 - 2026-12-11

- Includes everything in 2.3.33
- Objects (discs): the extra touch beside a standing disc is now ignored. The new touch display reports a touch that is no finger about a disc-width beside a standing disc (Windows' own touch markers show it, so it comes from the display). A touch that lands near a standing disc and stays still for 0.6 s is now taken for that stray: the screen no longer sees it, a press it was holding is let go without a click, and the visitor's taps on the pictures and films come through again. Taps, drags and fingers further from the disc work as before
- The table's disc report to the CMS now also counts the stray touches it hid (S)

## v2.3.33 - 2026-12-11

- Includes everything in 2.3.32
- Table: a card thrown at the LEFT edge now bounces back and stays on the table, as at the bottom edge (before it flew off to the front wall); even a hard throw that rebounds off the left edge stays on the table. Cards thrown to the top or the right go to the walls as before
- Objects (discs): no extra touch while a disc stands on the table. The disc's three feet are hidden from the screen from the first moment its shape is recognised (not only after the landing is confirmed); a foot that was already pressing something is let go without a click; the mouse that Windows makes from a touch no longer reaches the screen while anything touches the glass; and a film's scrub bar takes the visitor's finger, never a foot
- Table: the black overlay over the background film is now 55 % dark (it was 80 %), on every screen. The walls keep theirs
- A test run on the development PC no longer marks the site's media as synced in the CMS

## v2.3.32 - 2026-11-25

- Includes everything in 2.3.31
- Walls: a website no longer shows blurred first and sharp after. The small picture 2.3.31 put in front of a page while it loaded (a 480-pixel picture stretched over the wall) is gone from the walls; the tile stays dark until the page itself has drawn, sharp
- Kiosk mode: the table always covers the WHOLE screen. The window is checked against the screen twice a second and set to it, edge to edge with no frame, whenever it is smaller or moved (on site it stood as a smaller window with white around it). The table's report to the CMS now says the screen, the window and where it stands
- Objects (discs): the pictures of every disc subject are loaded ahead of time while the table is idle and kept in memory, so a disc's page opens with its pictures at once instead of loading them from disk when the disc lands
- Lighter on an older PC: the table now draws with Direct3D 11 (the graphics of 4th generation PCs have no Direct3D 12; Direct3D 12 stays as the fallback) and without anti-aliasing (nothing to smooth on a flat UI). On an older PC (Intel Core 2nd-6th generation, Intel HD graphics or under 8 GB of memory) the table draws at half rate after 15 s without a touch and goes back to full speed at the first touch, and the dashboard does not retake website previews in the background every day. Nothing on the screen changes
- The table's report to the CMS now also says the PC (processor, memory, graphics) and the frames a second it draws

## v2.3.31 - 2026-11-25

- Includes everything in 2.3.30
- Dashboard previews show at once: pictures of all ten built-in websites ship with the program, so every tile shows its page the moment the dashboard opens, also on a fresh table. Each is replaced by the live picture in the background, and a preview older than a day is taken again
- Websites open at once: the page's picture shows in the page window immediately and the live page takes over as soon as it has drawn. The web engine is started when the dashboard opens, so the first page does not wait for it. On the walls each tile shows its page's picture until the live page has drawn
- Table and walls in step both ways: a page swiped to a wall now stays open on the table too (before, it closed on the table). It is drawn at the wall's own shape, every touch on the table (tap, drag, two-finger zoom) is done on the wall's page, and every touch on the wall's page is done on the table. Closing it on the table leaves it on the wall. On the live page two fingers zoom the page; the window is moved and thrown with its grip
- Fewer adverts: FLIGHTAWARE and FLIGHT RADAR (a large advert panel, a video advert and promotions) are replaced by the ad-free Airplanes.live flight map: AIR TRAFFIC (the UAE and the Gulf) and FLIGHT RADAR (Dubai)
- Built-in website list, used while the CMS webpage list is empty (it was found empty on 2026-11-24): NCM RADAR, AIR TRAFFIC, LEISUNG, FLIGHT RADAR, WEATHER, MARINE, CYBER THREAT MAP, EARTH WINDS, NASA EARTH SATELLITES, LIVE EARTHQUAKES (the 2 x 5 PRESET order), plus WEBGL FLUID and JUBAIL ISLAND. Pages added in the CMS replace it as before
- Fixed: a page closed or replaced before it had loaded was saved with the PREVIOUS site's picture (on the test PC NCM RADAR showed Windy). Previews saved by older versions are not used any more
- Fixed: a black, grey, white or loading-screen picture was kept as a page's preview for good; such a picture is never kept now, and the page gets a second, longer look
- Fixed: websites only got a preview once somebody had opened them by hand; every website on the dashboard is now pictured by itself, whichever layout is open
- Fixed: tapping a tile while a preview was being taken in the background set that hidden page down on the table as a kept card
- Fixed: a site that ignored the request to open (seen after Flight Radar) is asked again after 8 s
- Cookie notices are answered on the table's page as they already were on the walls
- 2 x 5 PRESET and the wall map: each page on the table's wall map shows its picture, with its name along the foot
- Walls: a finger dragged on an ordinary web page scrolls it (before it only selected text); a drag on a map still moves the map, and a tap is still a click. Two fingers spread or pinched on a website zoom it. The Jubail Island page keeps its own touch exactly as before

## v2.3.30 - 2026-11-18

- Includes everything in 2.3.29
- One room, one trigger: a trigger code the table hears (SYSTEM_ON, SYSTEM_OFF, SYNC_PRESENCE) is passed to the walls at once over the table's own link, and a code the walls hear is passed to the table. The boot film, the black screen, the activation film and the opening of the home page now run on the table and on the walls together, even when the code reaches only one of the two PCs
- Before, each PC acted only on a code that arrived on its own UDP port. On site (2026-11-18) the walls PC received no code at all the whole day, so the walls could never follow
- The trigger PC and the camera PC now only have to reach ONE of the two PCs - the table is enough (its address and port are on the super admin's ADDRESSES page)
- A code that reaches both PCs is taken once
- SENDERS and the diagnostics list a code that came this way as 'passed on by the table' or 'passed on by the walls'
- The UDP SIGNALS switch and the accepted senders work as before

## v2.3.29 - 2026-11-18

- Includes everything in 2.3.28 (one copy per PC; no File Explorer 'Home' window when the table closes) - 2.3.28 was not published on its own
- Walls: the 3840 x 960 strip is now divided as the walls really are - front wall 1578 x 960, right wall 2262 x 960 (before: 1532 and 2308). The line where the front wall ends and the right wall begins moved 46 pixels to the right
- Front wall: the home logo, the sync page, the frame, thrown cards, films, pages and web pages are centred on and fill the 1578 wide wall
- Right wall: the logo in the header, the control keys, the IMG / VID / PDF keys and the thumbnail column keep their distance from the wall's new right edge; the media frame is 46 pixels narrower (904 instead of 950, and 1249 instead of 1295 on a page without thumbnails); the card rows, their arrows and the sync page are centred on the 2262 wide wall
- Jubail Island page: laid out on the same two walls; its markers stay on the same places of the picture, also where a marker was moved by hand on the walls PC
- Nothing else is changed. The table program is the same as 2.3.28 apart from the Jubail page it ships

## v2.3.27 - 2026-11-17

- Includes everything in 2.3.26
- The table hears the trigger again after a settings change: when the sender IP was changed while the table was running, the table closed its trigger listener and could not open it again on the same port, so it stayed deaf to SYSTEM_ON, SYSTEM_OFF and SYNC_PRESENCE until it was restarted (it reported 'UDP 9000 BUSY - held by SyncStream'). A new sender no longer closes the listener, and the listener's port can no longer be kept busy by the web engine
- Super admin on the table: on the ADMIN PIN pad, hold the word ADMIN for three seconds, then enter the super admin PIN. Its pages - UDP SIGNALS, SENDERS, ADDRESSES, DIAGNOSTICS, SYNC, SOFTWARE UPDATE - show the table and the walls together
- UDP from the table: switch the UDP signals on or off and change the port, the accepted sender and the presence sender with a number pad. The table takes a change at once, the walls take it over the link straight after, and it is saved to the CMS card. The UDP SIGNALS key moved from Admin - DISPLAY to the super admin
- SENDERS lists every PC that has sent a code to the table or the walls, with what it sent and whether it was taken or refused; one key accepts the selected PC as the sender
- ADDRESSES shows the table's and the walls' own IP and port - where the trigger PC must send
- Sync together, with real numbers: the table starts every sync and the walls run with it. Both pages show the same count (TABLE done / total, WALLS done / total) and the percentage of the work really done, and both close together. The bar no longer moves ahead of the real count
- Update restarts together: the walls fetch and check their package and wait for the table; table and walls then close in the same moment and start the new version together
- Update from the table reaches the walls again: two faults made it necessary to go to the walls. The table froze for a few seconds while it checked its download, lost the walls for that moment and then left them out as 'not linked'. And when the walls were told to update, they could not fetch their package from the table and stayed stuck until the walls program was restarted. Both are fixed
- The walls have no settings panel of their own any more (the hold at a wall's centre is gone): update, sync and UDP are all done from the table

## v2.3.26 - 2026-11-16

- Includes everything in 2.3.25
- A film pushed to the walls carries on where it stood: a film already playing on the table (from a disc's subject or from a page) started again from its beginning on the wall. The push now tells the wall where the film was, and the wall starts it there. A film sent to the wall without having played on the table starts at its beginning as before

## v2.3.25 - 2026-11-16

- Includes everything in 2.3.24
- A film pushed to the walls is heard from the walls only: the table program kept its own hidden copy of each wall card and played the film's sound there as well, so after a push - or after picking a film on the wall itself - the sound went on coming from the table PC. That copy is now silent. A film playing on the table itself is heard from the table as before

## v2.3.24 - 2026-11-16

- Includes everything in 2.3.23
- Each disc has its own look, set in the CMS (Object Recognition, open the disc): a page heading at the top of its page - none when left empty - and the logo at the centre of the ring: its own picture, the built-in one, or none. The PROLIFIC PROJECTS disc carries its heading and the Leisung logo; the Tesla disc is unchanged
- A subject without stat tiles no longer shows the two lines that stood in their place, and its story takes the room; a long story steps down a size instead of being cut off. Stat tiles for a disc's subject (three, value and label) are entered on the subject in the CMS
- SYNC on the table reads the discs at once: heading, logo and record follow the CMS on SYNC as well as on the regular check
- The table is the master of SYNC: pressing SYNC on the table starts the walls' own pass at the same moment and both show the syncing page together. The press is now also counted in the messages the table keeps sending, so a wall that missed the order itself still starts its pass with the next message it hears

## v2.3.23 - 2026-11-16

- Includes everything in 2.3.22
- A disc's subjects keep their own media when they carry the name of a page of the table: subjects named RETAIL, CORPORATE, GOVERNMENT or HOSPITALITY on a second disc handed their pictures, films and documents to the pages of the same name (every item twice on the page, none on the disc). Each subject of a later disc now has a card of its own, so the disc shows its own content and the pages keep theirs. Update the table and the walls before publishing such subjects in the CMS

## v2.3.22 - 2026-11-16

- Includes everything in 2.3.21
- Object recognition by the disc itself: Admin > OBJECT RECOGNITION records a disc (press RECORD, place the disc, let go) - the table reads the distances between its three points and keeps them. Once a disc is recorded, only a recorded disc opens the layer; another object, or three fingers, shows nothing. Until the first disc is recorded the table works as before
- More than one disc: each disc added in the CMS (Object Recognition) is recorded on the table and opens its own subjects - their names, copy, stats and media - up to four, one per quarter of the ring. A disc without published subjects, or switched off in the CMS, shows nothing
- A record of readings: every time three points stand on the table, the distances between them, where they stood and what they were read as are kept - the last two in Admin > OBJECT RECOGNITION, the last 400 in the CMS. The pane also shows what stands on the glass now, the match window (MATCH key) and a warning when two discs are too alike to tell apart
- UDP codes and network from the CMS: the trigger port, the allowed sender, the ON, OFF and presence codes follow the CMS (SyncStream > UDP codes & network) on the table and the walls within seconds, and are kept in config.json when the internet is away

## v2.3.21 - 2026-11-12

- Includes everything in 2.3.20
- Table and walls stay in touch through a blocked wall PC: on site the walls kept sending and the table kept hearing them, but nothing the table sent arrived at the walls any more (swipe push, SYNC, HOME and the wall's own picks all stopped). The table now also answers each wall over the very channel the wall opens itself, which a firewall or security program lets through; the walls keep calling for the table while they cannot hear it and re-open their receiver if it goes silent
- Update both together: a wall whose table (same network) runs a newer published version updates itself within seconds, so the table's UPDATE reaches the walls even when the link between them is down
- The disc keeps its place: three fingers put down elsewhere while the disc holds the table never pull the layer to them, and a finger beside the disc is never taken for one of its feet
- Admin > DIAGNOSTICS shows DISC COORDINATES (the three foot spacings of the last disc read) - kept for discs with other coordinates opening other content later; not active yet
- Both machines report what really arrives on the link, and the table reports its last disc visits, to the CMS

## v2.3.20 - 2026-11-12

- Includes everything in 2.3.19
- Swipe push, SYNC and the wall mirror reach the walls again: the table now sends every message out of EACH of its network connections (Wi-Fi and cable alike), not only the one Windows prefers - on the site's table PC Windows picked a cable that does not lead to the walls, so the walls heard nothing while the table still heard them
- The disc stays while it stands: one foot on the glass holds it, a foot the glass forgets and reports again is taken back where it stood, and feet fading one by one on a still disc get 2 s to come back. A real lift (the feet leaving together) still goes home at once
- The table reports each disc visit to the CMS (how long it stood, foot losses, how it ended)

## v2.3.19 - 2026-11-12

- Includes everything in 2.3.18
- Table and walls find each other directly: each machine reads the other's address from the CMS (where both report it every 10 s) and sends to it straight, as well as by broadcast - a table PC on two networks (Wi-Fi and Ethernet) used to broadcast on the wrong one, so no swipe or page reached the walls. The networks are re-checked every 15 s, so a Wi-Fi that joins late is used too
- Both machines report the link to the CMS every 10 s (table: whether it hears the walls; walls: whether they hear the table), so a link problem can be read remotely

## v2.3.18 - 2026-11-12

- Includes everything in 2.3.17
- HOME on the wall goes to the wall's home page at once, every time: it used to wait for the table's answer, so after a touch had opened the carousel on the wall (the table staying on its home page) HOME did nothing, and with the table not answering it did nothing at all. The table still gets the HOME and clears both walls as before
- All CMS content shows again on the table and the walls: the CMS gives at most 1000 rows per request and the shared media list has grown past that, so 206 of SyncStream's 745 media items (everything past row 1000) never arrived. The rows are now fetched in pages until the list ends

## v2.3.17 - 2026-11-11

- Includes everything in 2.3.16
- New UDP SIGNALS switch in Admin > DISPLAY (under DISC SOUND PACK): OFF takes the black screen away and goes straight to the main page on the table and the walls, and every UDP code (SYSTEM_ON, SYSTEM_OFF, SYNC_PRESENCE) is ignored; remembered after a restart, so the software opens on the main page until it is switched back ON. Back ON leaves the screen as it is - the next SYSTEM_OFF from the trigger PC starts the normal cycle again

## v2.3.13 - 2026-10-20

- Includes everything in 2.3.12
- Presence activation: the FIRST presence after each boot (SYNC_PRESENCE from the Vision PC, port 9000; SYSTEM_SHOW is the same message) plays a 10-second activation film behind the XP ZENTRUM logo on the table and both walls - the blue frame traces on, data rushes past, it ends on the frame and cross-fades into the normal background; the table stays on its home page
- Every later presence opens the carousel page (the walls follow the table); an unattended carousel returns to the landing after the usual two minutes; a presence during the boot loader plays the activation the moment the loader ends; presence from any PC other than the Vision PC is rejected and logged
- New settings in config.json: presence_code, vision_pc_ip (blank = the trigger PC 192.168.0.155), activation_file, activation_crossfade_ms (600), activation_enabled - the films sit in activation\ beside each exe and can be replaced without a rebuild

## v2.3.12 - 2026-10-19

- Includes everything in 2.3.11
- UDP trigger: SYSTEM_ON / SYSTEM_OFF and SYNCSTREAM_ON / SYNCSTREAM_OFF are both understood, with or without a leading slash
- UDP trigger diagnostics: the table and the walls now report their IP, whether port 9000 is open (and which program holds it if not) and the last messages they heard, with why each was taken or ignored
- If the trigger cannot get through (port taken, or a message ignored), a small grey line on the black screen says why; in normal use the screen stays pure black

## v2.3.11 - 2026-10-19

- Includes everything in 2.3.10
- UDP black screen / loader now answers the site trigger's own codes, SYSTEM_ON and SYSTEM_OFF - the same codes, port 9000 and sender 192.168.0.155 the working UDP_XP_Fix uses, received the same way, so one trigger drives every system
- A config.json still holding SYNCSTREAM_ON / SYNCSTREAM_OFF moves to SYSTEM_ON / SYSTEM_OFF by itself

## v2.3.10 - 2026-10-19

- Includes everything in 2.3.9
- UDP black screen / loader now listens on port 9000 and takes commands only from the trigger PC 192.168.0.155 (SYNCSTREAM_ON plays the loader and opens the app, SYNCSTREAM_OFF fades back to black)
- A config.json made by 2.3.9 with its first defaults moves to the new port and sender by itself; anything set by hand is kept

## v2.3.9 - 2026-10-18

- Includes everything in 2.3.8
- UDP black screen and loader on the table and the walls: the app starts on pure black; UDP 'SYNCSTREAM_ON' plays the XPZ boot loader once and fades into the app; 'SYNCSTREAM_OFF' fades back to black
- While black or loading, touch, mouse, the disc and RFID cards are ignored and the sound is muted; the app keeps running underneath
- config.json and loader/loader.mp4 next to each exe (made on first run): port 7000, sender IP, codes, loader file and fade times - replace loader.mp4 to change the loader, no rebuild

## v2.3.8 - 2026-10-14

- Includes everything in 2.3.7
- Kiosk: three- and four-finger gestures (any number of fingers) can no longer take the table away - Task View, the app switcher, Start, search and show desktop are dismissed the instant they open and the table stays in front (reproduced and tested with injected multi-finger touches)
- Kiosk: the table refuses to close unless it is meant to - Alt+F4, EXIT APPLICATION, a software update or Windows shutting down; a tap on Task View's X or any other close is turned down
- Kiosk: Alt+F4 now closes the table (it was blocked before) and gives the desktop back

## v2.3.7 - 2026-10-09

- Includes everything in 2.3.6
- Kiosk (the disc switching the table away): the table now takes the front back within a third of a second if anything else does - an app switch, Task View, search, another desktop - and undoes a minimise at once; Task Manager and Windows prompts stay usable
- Kiosk: the Windows shell restarts once by itself so the three/four-finger gesture switch takes hold without restarting the PC, and kiosk is switched ON on every table with this update
- Walls: IMG / VID / PDF now stand in their own column beside the side controls, level with RESET, HOME and BACK; the media frame and thumbnails moved slightly left to make room
- Walls: a page opens on its VIDEO family when it has films (walls only - the table keeps its own start); any family tap takes over
- Walls: easier touch - wider hit areas on every side key and family key, keys act as the finger lands, and a slightly wobbling tap is no longer mistaken for a swipe

## v2.3.6 - 2026-10-08

- Includes everything in 2.3.5
- Kiosk mode: placing the disc no longer drops the table to the desktop - Windows' three- and four-finger touch gestures are switched off while kiosk is on (final after one restart of the table PC), and the table snaps straight back full screen if anything minimises it
- Kiosk mode is now ON by default on a table that never chose; Settings > DISPLAY > KIOSK MODE still turns it off
- Table: new VOLUME key at the right of the task bar - tap it and a volume slider opens above it; drag or tap to set the level for the table and both walls
- Volume now really changes the films' sound (table and walls); the wall's VOL + / - keys change the wall's sound at once and keep the table in step
- Walls: the side keys (cast, play, reset, home, back, volume) act the moment the finger lands instead of on release, so a press is never lost

## v2.3.5 - 2026-10-08

- Includes everything in 2.3.4
- Settings > DISPLAY: new KIOSK MODE button - one press locks the table to SyncStream, press again to unlock
- Kiosk mode keeps the app on top, hides the Windows task bar, turns off Windows edge swipes and blocks the Windows key, Alt+Tab and Alt+F4
- The choice is remembered across restarts and updates; EXIT APPLICATION in settings always gives the desktop back

## v2.3.4 - 2026-10-03

- Includes everything in 2.3.3
- Dashboard 1x1: JUBAIL ISLAND sits beside WEBGL FLUID - one touch opens the Jubail Island interactive image wall across both walls as one canvas
- Walls: visitors can touch pages on the wall - Jubail's locators, previews, island tour and day/sunset/night; the wall map on the table shows it standing and CLEAR WALLS takes it down
- Jubail Island runs unchanged inside the app: its films and island sound are in a format the wall's browser plays, and it sits in each wall's own page layer - thrown cards, the update page and the wall settings still show over it
- Opening the WebGL fluid (dashboard or RFID tag) or sending a page to the right wall closes Jubail first, so two things never stand on a wall at once
- The table shows Jubail's own poster in the 1x1 rack and never loads it unseen for a thumbnail (no hidden sound or film on the table)

## v2.3.3 - 2026-10-01

- Includes everything in 2.3.2
- Table: a photo or page opened over a section's text now dims the words beneath it, so the two never fight for attention
- Table: the row titles (EXPLORE / OUR EXPERIENCE / CENTRE) keep one even line spacing
- Admin: the row names read more clearly against the dark panel

## v2.3.2 - 2026-10-01

- Includes everything in 2.3.1
- Walls: every dashboard page now loads - engines start one at a time so none is left dark, each new site gets its own fresh engine, and no page ever shows on the wrong tile or repeats
- Walls: pages appear as soon as they have drawn (about 1-3 s each); the 2x5 PRESET fills both walls in under 10 s
- Walls: no more freezing or lag while pages load - each page's picture is uploaded once per frame
- Walls: cookie notices on dashboard pages are answered automatically (the privacy-keeping choice first), so the live data shows
- Walls: the background film is 65% visible
- Walls: an update that stalls falls back to downloading from the internet; CLEAR WALLS also clears walls on older versions

## v2.3.1 - 2026-10-01

- Includes everything in 2.3.0
- Table: keys and source tiles no longer shake - the press is steady, pressed about the key's own centre, and a flickering touch reads as one press
- Dashboard: a page sent to a wall also reaches a wall still on an older version

## v2.3.0 - 2026-09-30

- RELEASE 2.3 - Dashboards, wall tiling and touch
- Includes everything in 2.2.5
- Dashboard 1x2: swipe a page UP and it goes to the front wall, swipe it RIGHT and it goes to the right wall - each full screen
- Dashboard 2x5 DYNAMIC: pages split their wall as they arrive - one fills it, two sit side by side, three split the right half, four make even quarters, a fifth replaces the page that stood longest; every split glides into place
- Dashboard 2x5 PRESET: ten pages assigned in the CMS (Webpages - 2x5 PRESET slot) open across both walls at once, two rows of five
- Dashboard: a live map of both walls shows every page where it stands, with a close key on each; CLEAR WALLS empties them
- Every key presses in the moment it is touched, and the layout and mode in force stay lit in orange
- Disc: the pointer and the selection turn the same way as the hand; the disc follows the three fingers at once with no sticking; four fingers never open it
- Disc: a model's PDF pushed to a wall is paged from the table - the pager and the strip move the wall's page, and a page turned on the wall moves the table
- Walls: the card carousel drags 1:1 under the finger from anywhere (on a card too), throws with momentum and snaps a card to the middle; a side card tapped glides to the middle, the middle one opens
- No more white flashes: pictures still on screen are never freed, films swap only on their first frame, and web pages show only once drawn

## v2.2.5 - 2026-09-30

- Includes everything in 2.2.4
- Disc: the reading column no longer drifts or flickers when the disc turns quickly - the name, rule, tagline and story stay in place and never overlap
- Pages on the table: the number, title, rule and story stack by the words' own height - the rule always under the title, even gaps on every page

## v2.2.4 - 2026-09-29

- Includes everything in 2.2.3 (not rolled out on its own)
- Row cards on the table and the walls take the new frame: a stepped top-right cut, the bottom-left corner open with a small bracket, a barcode strip and a dot grid
- The corner bracket marks are gone from every frame, on the table and the walls
- The admin pad reads ADMIN with flat HUD keys (no glass); the wall's admin panel has the same frame and is smaller
- Disc: a solid orange pointer inside the ring and an open, underlined model name outside it
- Dashboard: the title and the three layouts are aligned as one centred group
- Walls: everything done on the wall drives the table too - touching the landing, sliding the row and tapping a card; a card tap on the wall now opens it
- Walls: the page's media frame and thumbnail column have the table's frame shape and sit inside the wall's frame; the thumbnails are plain, the selected one glows orange
- Walls: a page with only films (WHO WE ARE) plays its film; the sync page shows on the front wall too; HOME and BACK without circles
- New icons in the theme: the dashboard door (a video wall with its operator), the PDF mark, a filled back arrow, and the Tesla emblem at the centre of the disc
- Walls: a RESET key on the rail runs the content again from the start; the rail's keys stand at one even spacing
- Table: the dashboard key sits bottom-left, and every task bar icon is drawn at the same visible size as HOME
- Disc: model names in Krophed with even spacing; the chosen one big and bold after the leader's dot, the others small and soft
- Dashboard: the tile fills stay inside their frames; the old lines, the captions and the grip icon are gone (drag a page from its top edge to send it to a wall)
- Walls: the page copy starts just under its heading; the heading and copy sit on a soft dark pool over the backdrop; BACK TO shows on pages only
- Photos, films, PDFs and disc cards go to the FRONT wall only; dashboard web pages go to the RIGHT wall only, full screen, with one finger - and the table's copy closes once it is thrown
- Dashboard pages on the table have a close button; in full screen HOME and BACK stay on the task bar
- Three quick taps on the table clear the walls
- Disc: the pointer turns live with the disc (its printed triangle); the lamp follows the short way round; no underline under the model name
- Walls: HOME and BACK in the middle of the rail, volume at the foot; IMG / VID / PDF keys under the thumbnails; the thumbnails and the row slide smoothly under the finger; keys lift and turn orange under the finger like the table's (white otherwise); the wall's panels are frosted glass over the backdrop; a page with no thumbnails has no panel - the media frame goes wide and IMG / VID / PDF stand beside it

## v2.2.3 - 2026-09-29

- Includes everything in 2.2.2
- Row cards on the table and the walls take the new frame: a stepped top-right cut, the bottom-left corner open with a small bracket, a barcode strip and a dot grid
- The corner bracket marks are gone from every frame, on the table and the walls
- The admin pad reads ADMIN with flat HUD keys (no glass); the wall's admin panel has the same frame and is smaller
- Disc: a solid orange pointer inside the ring and an open, underlined model name outside it
- Dashboard: the title and the three layouts are aligned as one centred group
- Walls: everything done on the wall drives the table too - touching the landing, sliding the row and tapping a card; a card tap on the wall now opens it
- Walls: the page's media frame and thumbnail column have the table's frame shape and sit inside the wall's frame; the thumbnails are plain, the selected one glows orange
- Walls: a page with only films (WHO WE ARE) plays its film; the sync page shows on the front wall too; HOME and BACK without circles
- New icons in the theme: the dashboard door (a video wall with its operator), the PDF mark, a filled back arrow, and the Tesla emblem at the centre of the disc
- Walls: a RESET key on the rail runs the content again from the start; the rail's keys stand at one even spacing
- Table: the dashboard key sits bottom-left, and every task bar icon is drawn at the same visible size as HOME
- Disc: model names in Krophed with even spacing; the chosen one big and bold after the leader's dot, the others small and soft
- Dashboard: the tile fills stay inside their frames; the old lines, the captions and the grip icon are gone (drag a page from its top edge to send it to a wall)
- Walls: the page copy starts just under its heading; the heading and copy sit on a soft dark pool over the backdrop; BACK TO shows on pages only
- Photos, films, PDFs and disc cards go to the FRONT wall only; dashboard web pages go to the RIGHT wall only, full screen, with one finger - and the table's copy closes once it is thrown
- Dashboard pages on the table have a close button; in full screen HOME and BACK stay on the task bar
- Three quick taps on the table clear the walls
- Disc: the pointer turns live with the disc (its printed triangle); the lamp follows the short way round; no underline under the model name
- Walls: HOME and BACK in the middle of the rail, volume at the foot; IMG / VID / PDF keys under the thumbnails; the thumbnails and the row slide smoothly under the finger; keys light orange like the table's (PLAY while a film plays); pages without thumbnails use a wide media frame

## v2.2.2 - 2026-09-29

- Includes everything in 2.2.1
- Updating from the table no longer stops when the walls can't answer: the table updates itself and says why the walls didn't follow
- UPDATE WALLS: when the table is already current but the wall is behind, the update pane updates the walls alone
- Wall settings: hold the centre of either wall for 3 seconds, enter the PIN, and the wall updates itself from the release
- Two minutes with no hand on the table or the wall (content playing or not): the table goes home and the walls clear
- Content pushed to the walls stays put: no more blink when the table is on its home page
- Disc: only the disc's three feet drive it; one finger on the ring or its names does nothing
- Disc: the selection always travels clockwise, with an orange pointer inside the ring on the selected model
- Disc: the video controls and the PDF pager sit in the media panel, between the picture and the IMG/PDF/VID marks
- A flick sends a card to the wall the moment it's released
- WebGL fluid: no glow; tapping the card opens it and it stays after the card is lifted (close ring, BACK, HOME or two minutes idle end it); a second read of the card no longer wipes it

## v2.2.1 - 2026-09-28

- Includes everything in 2.2.0: the walls update with the table, roll back, the new home row, wireframe on the walls, the cloud sync page
- The frame's glow is gone on every page, table and walls: every line at one even brightness
- Row cards carry pictures again - from the content already in the console (the first photo, a story page's artwork, a still from a film); a picture set in the card's HERO field wins
- The walls' cards are the table's card, same to same: the thin breathing halo, the orange frame, the scan light, no number
- The right wall is touched like the table: the cards slide under the finger with momentum, a touch on the landing opens the row, the thumbnails page with a swipe; the wall follows the table again after 90 s alone
- Websites go to the walls: a SWIPE TO WALL grip on every page (from full screen too); on the wall the page fills the whole wall
- The fluid is ONE canvas across both walls - a finger drawn from the front wall flows straight on to the right wall
- Disc: four quadrants, one per model, with the orange SELECTED plate on the lit quadrant; the model column beside the frame is gone
- Video controller: a film on a wall reports its clock, progress, play/pause, mute and loop back to the table, so the dock reads and drives it for real; the progress bar scrubs on drag
- The dashboard no longer shows the IMG / PDF / VIDEO keys
- The walls' background film is framed per wall like the table's (no stretching) under the table's grid

## v2.1.2 - 2026-09-08

- White flash after opening media fixed: film targets start black and the picture only swaps on the first decoded frame
- Object recognition: the dial sits on the disc's true centre (circumcentre of the feet, not the triangle's centroid)
- Object recognition: tapping the second film on the strip opens the second, not the first
- RFID: reader status and last tag shown in Admin > Diagnostics; errors and waiting state logged
- Dashboard pages: dark pane and LOADING notice while a site loads; the browser engine gets 30 s to start
- New swirling-fluid backdrop under an 85% black overlay
- Fluid wall reacts to touch only: no opening burst, no timed stirring
- RFID: if the configured reader never attaches, the app listens for any reader after 20 s; shared readers found through the Phidget Network Server
- Object recognition: the layer appears within a tenth of a second of placing the disc and goes home a quarter second after lifting it
- Object recognition: the disc follows only its own three feet; touching the content never moves the dial
- RFID: works with whichever reader is plugged in (no serial to configure); Diagnostics says plainly when another program such as the Phidget Control Panel is holding the reader
- Admin > BRAND: change the logo, place the corner mark (four corners, three sizes, three clear spaces) on a clear-space preview, switch the mark on or off, and change the background to an MP4 film or a JPG/PNG image
- The XP ZENTRUM mark sits in the top-right corner of every page; one logo change reaches every page, the landing wordmark included
- Brand files come from the Brand folder next to the app, the data folder's Brand folder, or the CMS media library; the choice is kept across updates
- The corner mark sits on the header line, right-aligned, resampled sharp to its exact pixel size, and stays off the landing page
- Admin frame enlarged to 1000 x 720 so every pane fits; the reader status is shorter
- Object recognition: the media strip is a slider - the current item large and centred over the family marks, the next one peeking at the edge; swipe or tap the edge to bring it in, tap the item to open it; a lone item stands centred; the pop-up lands at the centre of the glass
- RFID fixed at the root: the app itself was holding the reader (Unity's input layer opened it as a USB device); a card on the reader now triggers its content. Also: the reader is re-opened until it attaches, and Admin > Diagnostics has FREE THE READER, which stops the Phidget Control Panel that Windows starts at every login and removes its autostart with one prompt
- Liquid-glass material on the pin pad keys, the BRAND chips and buttons, the picker tiles and the logo preview: frosted body, pooled highlight, refraction band along each shape
- TAP TO BEGIN and the HOME breadcrumb line removed

## v2.1.1 - 2026-09-08

- WEBGL FLUID wall page in the dashboard: the 1x1 layout offers only the fluid, split layouts offer the websites
- Fluid page shipped inside the app: full screen, no control panel, settings fixed
- Pages can be addressed as app://<name> from the CMS webpages list
- RFID: a tag on the table's Phidget reader opens its assigned content full screen; lifting it returns home (rfid.json)
- Full-screen pages render at the screen's own resolution (4K on the 4K table); the tag's page covers the glass edge to edge
- One master controller at the side of the glass: the film transport and the page turner follow the item in hand; nothing on the pop-ups; shown only for a film or a document, on the main page and in object recognition
- Admin PIN pad and settings page in the HUD frame; chamfered glass keys and buttons; the rounded plates are gone
- Admin pages set in Inter; captions and rows aligned
- Sync page: the cloud plays forward and back; the loader is a live timer with the elapsed time and file count

## v2.1.0 - 2026-09-08

- Software Update tab in Admin: check, download and install new builds
- Video controls on every film card, including the object-recognition layer
- Transport dock rebuilt: live clock, play/pause, mute, loop, seek all working
- Vector icon set (Material Symbols) replaces pixelated glyphs
- Media strip scrolls freely with end walls; dial ring on the left column
- Admin PIN pad and settings page on glass plates; footer overlap fixed
- Video posters bake reliably; free-scroll strip no longer resets on CMS refresh

