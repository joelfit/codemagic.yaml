workflows:
  android_apk_phone_only:
    name: Android APK (phone-only)
    max_build_duration: 60
    instance_type: mac_mini_m1
    environment:
      flutter: stable
      xcode: latest
    scripts:
      - name: Install dependencies
        script: |
          flutter --version
          flutter pub get
      - name: Generate platform folders (android/ios) if missing
        script: |
          if [ ! -d "android" ]; then
            flutter create .
          fi
      - name: Ensure Android permissions
        script: |
          MANIFEST=android/app/src/main/AndroidManifest.xml
          grep -q 'android.permission.CAMERA' "$MANIFEST" || sed -i '' '1s;^;<uses-permission android:name="android.permission.CAMERA"/>\n;' "$MANIFEST"
          grep -q 'android.permission.ACTIVITY_RECOGNITION' "$MANIFEST" || sed -i '' '1s;^;<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION"/>\n;' "$MANIFEST"
      - name: Build APK
        script: |
          flutter build apk --release
    artifacts:
      - build/app/outputs/flutter-apk/app-release.apk
