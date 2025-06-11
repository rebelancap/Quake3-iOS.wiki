# Building Quake3-iOS

## Prerequisites
- Xcode (latest version recommended)
- iOS Developer Account (free or paid)
- Quake 3 Arena game files (baseq3 folder)

## Step-by-Step Instructions

**1. Clone the Project**
- Open Xcode
- File → Clone Repository
- Enter: `https://github.com/rebelancap/Quake3-iOS`
- Choose a location and clone

**2. Add Game Files**
- In Xcode, select the **Quake3-iOS** target
- Go to **Build Phases** tab
- Expand **Copy Bundle Resources**
- Click the **+** button at the bottom
- Select **Add Other...**
- Browse to your `baseq3` folder (contains game files like pak0.pk3)
- Select the folder and click **Add**
- Choose **Create folder references** (important!)
- Click **Finish**

**3. Configure Signing**
- Select the **Quake3-iOS** target
- Go to **Signing & Capabilities** tab
- Change **Team** to your Apple Developer account
- Change **Bundle Identifier** to something unique (e.g., `com.yourname.quake3ios`)

**4. Build and Run**
- Connect your iOS device
- Select your device from the scheme dropdown (top left)
- Click the **Play** button or press **Cmd+R**

## Notes
- You'll need legitimate Quake 3 Arena game files
- First build may take several minutes
- Make sure your device is trusted for development (Settings → General → VPN & Device Management)