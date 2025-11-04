# OMAPI Stinks

An Android application to log OMAPI (Open Mobile API) calls on Android devices.

## Overview

This application logs OMAPI calls made by applications and system services, providing visibility into Secure Element (SE) communication. Perfect for debugging mobile payment apps, SIM toolkit applications, and any app that uses Secure Elements.

## Features

- **Real-Time Logging**: Logs appear in the UI app via broadcast IPC
- **Dual Package Support**: Supports both legacy (`org.simalliance.openmobileapi`) and modern (`android.se.omapi`) OMAPI packages
- **Modern Material Design UI**: Clean, card-based interface
- **No Special Permissions**: Works without file access or special permissions

## Requirements

- Android 9.0 (API 28) or higher

## Installation

```bash
# Build from source
./gradlew assembleDebug

# Install
adb install app/build/outputs/apk/debug/app-debug.apk
```

## How It Works

The application receives logs via Android broadcast and displays them in real-time with Material Design cards.

## Building from Source

```bash
git clone https://github.com/yuki-js/felicity-in-tsukuba.git
cd felicity-in-tsukuba
./gradlew assembleDebug
# APK will be in: app/build/outputs/apk/debug/app-debug.apk
```

## CI/CD

This project includes GitHub Actions workflows for:
- Automated debug and release builds
- Lint checking
- APK artifact uploads (30-day retention)

## References

- [GlobalPlatform Open Mobile API Specification v3.2.0.13](https://globalplatform.org/wp-content/uploads/2018/04/GPD_Open_Mobile_API_Spec_v3.2.0.13_PublicReview.pdf)
- [Android OMAPI Documentation](https://developer.android.com/reference/android/se/omapi/package-summary)

## License

This project is provided as-is for educational and debugging purposes.

## Contributing

Pull requests are welcome! Please ensure:
- Code follows existing style
- Both debug and release builds succeed
- Lint checks pass

---

**Note**: This application is for debugging and analysis purposes.
