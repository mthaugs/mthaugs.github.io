# Aircraft Ceiling Projector

An inexpensive real-time aircraft tracking visualization that projects aircraft flying overhead onto your ceiling, roughly scaled to their actual positions in the sky.

## 🎯 Project Overview

This project uses free aircraft tracking data (ADS-B) from the OpenSky Network to display aircraft positions on your ceiling via a projector. Aircraft are shown in their relative positions and scaled by altitude, creating an immersive overhead view of air traffic.

## 🛠️ Hardware Requirements

### Minimum Setup (Budget: ~$100-150)
- **Projector**: Any inexpensive mini projector (720p or better)
  - VANKYO, YABER, or similar budget projectors ($80-150)
  - Must have HDMI input
  - Brightness: 2500+ lumens recommended for darker rooms
- **Computing Device**: Any of these will work:
  - Raspberry Pi 4 or 5 ($35-75)
  - Old laptop or desktop
  - Mini PC (like Beelink, $100-150)
  - Even an old tablet with a display output adapter
- **Mount**: Tripod or shelf to position projector facing ceiling
- **Internet Connection**: Wi-Fi or Ethernet

### Recommended Setup (Budget: ~$200-300)
- Better projector with higher brightness (3500+ lumens)
- Raspberry Pi 5 with case and power supply
- Proper projector mount or ceiling bracket
- Wireless keyboard/mouse for easy control

## 📦 Software Setup

### Option 1: Simple Setup (Recommended)
1. Connect your computing device to the projector via HDMI
2. Open a web browser (Chrome, Firefox, or Edge recommended)
3. Navigate to: `file:///path/to/aircraft-projector.html`
   - Or host it on GitHub Pages and access via URL
4. Follow the on-screen instructions

### Option 2: GitHub Pages (Access from Anywhere)
If this repository is published to GitHub Pages:
1. Access the projector at: `https://yourusername.github.io/aircraft-projector.html`
2. Works on any device with a browser
3. Can bookmark for easy access

### Option 3: Raspberry Pi Setup
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Chromium browser if not present
sudo apt install chromium-browser -y

# Download the HTML file
wget https://yourusername.github.io/aircraft-projector.html

# Open in browser (kiosk mode for fullscreen)
chromium-browser --kiosk --app=file:///home/pi/aircraft-projector.html
```

For auto-start on boot, add to `/etc/xdg/lxsession/LXDE-pi/autostart`:
```
@chromium-browser --kiosk --app=file:///home/pi/aircraft-projector.html
```

## 🚀 Usage Instructions

### First Time Setup
1. **Get Your Location**:
   - Click "Use My Location" button (easiest)
   - Or manually enter your latitude/longitude
   - Tip: Use Google Maps, right-click your location → see coordinates

2. **Configure Settings**:
   - **Radius**: How far to look for aircraft (default 50 km)
   - **Max Altitude**: Filter out high-altitude aircraft (default 12,000m / ~40,000ft)
   - **Refresh Rate**: How often to update (10 seconds recommended)
   - **Display Mode**:
     - "Realistic Scale": Aircraft positioned exactly as in sky
     - "Spread Out": Uses more screen space, easier to see all aircraft

3. **Start Tracking**:
   - Click "Start Tracking"
   - Aircraft should appear within 10-30 seconds

### Understanding the Display

- **Aircraft Icons**: Triangles pointing in direction of travel
  - Size: Larger = lower altitude (closer to you)
  - Color: Brighter cyan = lower altitude, darker blue = higher altitude

- **Labels** (if enabled):
  - Top line: Aircraft callsign/flight number
  - Middle: Altitude in feet
  - Bottom: Speed in knots

- **Trails**: Dotted lines show recent flight path

- **Compass**: Lines indicate North, East, South, West

- **Range Circles**: Show distance from your location

### Keyboard Shortcuts
- `H` - Hide/show help panel
- `C` - Hide/show control panel

## 🔧 Configuration Tips

### For Best Experience

1. **Room Setup**:
   - Darker room = better visibility
   - White or light-colored ceiling works best
   - Position projector 6-10 feet from ceiling

2. **Location Selection**:
   - If near airport: Use smaller radius (20-30 km) for less clutter
   - If rural: Use larger radius (80-100 km) to catch more aircraft

3. **Altitude Filtering**:
   - Lower max altitude (6000m) = only see approaching/departing flights
   - Higher max altitude (12000m) = see cruise-altitude traffic too

4. **Refresh Rate**:
   - 10 seconds: Good balance (recommended)
   - 5 seconds: More updates but may hit API rate limits
   - 30 seconds: Less network usage, smoother on slower devices

### Performance Optimization

- Disable trails if performance is slow
- Use "Spread Out" mode if aircraft overlap
- Reduce radius if too many aircraft
- Increase refresh rate if jerky updates

## 📡 Data Source

This project uses the free **OpenSky Network API**:
- Data from ADS-B receivers worldwide
- Updates every few seconds
- Free tier limitations:
  - Anonymous: 100 API calls/day
  - Registered: 400 API calls/day
  - Rate limit: 10 seconds between calls

**Note**: If you live in an area with little ADS-B coverage, aircraft data may be limited. Check coverage at: https://opensky-network.org/network/facts

## ⚠️ Troubleshooting

### "No aircraft found in area"
- Check your location is correct
- Increase radius
- Verify you have internet connection
- Confirm aircraft are actually overhead (use FlightRadar24 to verify)
- Check OpenSky Network status

### "API Error 429"
- You've hit rate limit
- Increase refresh rate to 15-30 seconds
- Wait a few minutes and try again

### Aircraft Not Updating
- Check internet connection
- Verify "Last update" timestamp is recent
- Click "Stop" then "Start" to restart

### Browser Performance Issues
- Disable trails
- Close other browser tabs
- Use hardware acceleration in browser settings
- Try different browser (Chrome usually fastest)

### Projector Setup Issues
- Ensure HDMI connection is secure
- Set projector to landscape mode (not portrait)
- Adjust keystone correction on projector
- Make sure browser is in fullscreen (F11)

## 🎨 Customization Ideas

Want to enhance the project? Here are some ideas:

1. **Add Sound Effects**: Play subtle sounds when new aircraft appear
2. **Weather Integration**: Show weather conditions affecting flights
3. **Historical Playback**: Record and replay air traffic from specific times
4. **Multi-Airport View**: Highlight specific airports and their traffic
5. **Alert System**: Notify when specific aircraft or flight numbers appear
6. **Augmented Reality**: Overlay aircraft names on actual ceiling positions using camera tracking

## 🌐 Browser Compatibility

- ✅ Chrome/Chromium (Recommended)
- ✅ Firefox
- ✅ Edge
- ✅ Safari
- ⚠️ May have issues on very old browsers (IE11, etc.)

## 📝 Technical Details

### Technologies Used
- Pure HTML5/CSS3/JavaScript (no frameworks required)
- Canvas API for rendering
- Geolocation API for position
- OpenSky Network REST API
- LocalStorage for settings persistence

### Coordinate System
- Latitude/longitude converted to relative distances
- Scaled to fit screen with compass orientation
- Altitude affects visual size and brightness
- Heading determines aircraft rotation

### API Endpoint
```
https://opensky-network.org/api/states/all?lamin={lat_min}&lomin={lon_min}&lamax={lat_max}&lomax={lon_max}
```

### Privacy Notes
- Your location is only stored locally (localStorage)
- No data sent to any server except OpenSky API
- All processing happens in your browser
- No tracking or analytics

## 🤝 Contributing

Ideas for improvements:
- Add support for local ADS-B receivers (dump1090)
- Integrate additional aircraft databases
- Add aircraft photos/information
- Create mobile app version
- Add VR/AR support

## 📄 License

This project is provided as-is for personal use.

OpenSky Network data is subject to their terms of use: https://opensky-network.org/about/terms-of-use

## 🔗 Useful Links

- [OpenSky Network](https://opensky-network.org/)
- [ADS-B Exchange](https://www.adsbexchange.com/)
- [FlightRadar24](https://www.flightradar24.com/)
- [ADS-B on Wikipedia](https://en.wikipedia.org/wiki/Automatic_Dependent_Surveillance%E2%80%93Broadcast)

## 💡 Tips for Best Experience

1. **Timing**: Most air traffic during business hours (7am-10pm)
2. **Location**: Near airports or flight paths = more aircraft
3. **Position**: Place projector to get largest ceiling coverage
4. **Ambient**: Dim room lights for better contrast
5. **Updates**: Refresh browser occasionally if left running for hours

## 🎓 Educational Use

Great for:
- Teaching kids about aviation
- Understanding air traffic patterns
- Learning about ADS-B technology
- STEM projects
- Flight enthusiast gatherings

---

**Enjoy your aircraft ceiling projector! ✈️**

For issues or questions, please open a GitHub issue or contribute improvements via pull request.
