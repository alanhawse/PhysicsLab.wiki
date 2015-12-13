# Design
# Icon
0. Open "Images.xcassets"
1. Click on the icon you need (for instance AppIcon)
2. Figure out the required density.  On the Images.xcassets screen it will say the density of the icon needed e.g. "iPhone ... 29pt" means that it needs to be 29pts/inch
3. Figure out the size.. it will be 1x or 2x or 3x or ... a 29pt/inch 2x image is 58x58 pixels
4. Open the full-size Icon in Gimp
5. Select "Image->Scale Image"
6. Pick the right density aka number of pixels per inch
7. Pick the right width and height
8. Press scale
9. Export the image with "File->export as" make it a PNG with the name being Icon-pixes@size.png ... e.g. Icon-28@2.png
10. Drag it from the finder into the Images.xcassets screen

# How to setup Testflight
1. http://code.tutsplus.com/tutorials/ios-8-beta-testing-with-testflight--cms-22224
2. http://itunesconnect.apple.com

# How to release on Testflight
1. Change the build number on the Xcode project settings screen 
2. Create an Archive Product->Archive
3. Submit to App Store... 
This will automatically submit the app for internal testing and will flow through onto the internal testers phones