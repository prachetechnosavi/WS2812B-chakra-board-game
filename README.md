# WS2812B-chakra-board-game
This engaging game is made using WS2812B led strip, ESP8266 wemos D1 mini, Arduino IDE and ChatGPT.
You need to interface three push buttons, one switch to fire, another to rotate player clockwise
and last one to rotate anti-clockwise.
Once you start to win frequently you can make this game even more challenging by changing in the code
GAME_FRAME_DELAY 30 , WIN_SCORE 240,  LONG_PRESS_TIME  80, FAST_MOVE_DELAY  1, FAST_MOVE_STEPS  1,
uint8_t scoreLEDs = score/10 // inside drawstatus() func, and lastly to increase speed inside updateEnemy()
int enemyDelay = 600 - score * 2;
if (enemyDelay < 350)
    enemyDelay = 350;

