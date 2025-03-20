## General
### void rSetMaxFPS(int fps)
### float rGetDelta()
### bool rIsGameLooping()
### void rSleep(double seconds)
## Mouse
### rVector2 rGetMousePosition()
### void rSetMousePosition(rVector2 position)
### void rShowCursor()
### void rHideCursor()
### bool rIsCursorHidden()
### bool rIsCursorOnScreen()
## Window
### void rSetWindowTitle(std::string title)
### int rGetWindowWidth()
### int rGetWindowHeight()
### rVector2 rGetWindowSize()
### void rSetWindowSize(rVector2 size)
### void rSetWindowOpacity(float opacity)
### void rSetWindowPosition(rVector2 position)
### rVector2 rGetWindowPosition()
## Randomness
### void rSetRandomSeed(unsigned int seed)
### int rGetRandomValue(int min, int max)