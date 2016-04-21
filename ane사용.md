ane를 사용해서 새로운 Activity를 시작하고싶다면 *-app.xml에서 
```
<android>
        <manifestAdditions><![CDATA[
			<manifest android:installLocation="auto">
			    <!--See the Adobe AIR documentation for more information about setting Google Android permissions-->
			    <!--Removing the permission android.permission.INTERNET will have the side effect
		of preventing you from debugging your application on your device-->
			    <uses-permission android:name="android.permission.INTERNET"/>
			    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
			    <!--<uses-permission android:name="android.permission.READ_PHONE_STATE"/>-->
			    <!--<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>-->
			    <!--The DISABLE_KEYGUARD and WAKE_LOCK permissions should be toggled together
		in order to access AIR's SystemIdleMode APIs-->
			    <!--<uses-permission android:name="android.permission.DISABLE_KEYGUARD"/>-->
			    <!--<uses-permission android:name="android.permission.WAKE_LOCK"/>-->
			    <!--<uses-permission android:name="android.permission.CAMERA"/>-->
			    <!--<uses-permission android:name="android.permission.RECORD_AUDIO"/>-->
			    <!--The ACCESS_NETWORK_STATE and ACCESS_WIFI_STATE permissions should be toggled
		together in order to use AIR's NetworkInfo APIs-->
			    <!--<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>-->
			    <!--<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>-->
			    <application android:enabled="true">
					<activity android:excludeFromRecents="false">
						<intent-filter>
							<action android:name="android.intent.action.MAIN"/>
							<category android:name="android.intent.category.LAUNCHER"/>
						</intent-filter>
					</activity>
					<activity
	    				android:name="com.freshplanet.ane.AirImagePicker.AirImagePickerActivity"
	   					android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|fontScale"/>
	   				<activity
	    				android:name="com.dialog.ImagePickerActivity"
	   					android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|fontScale"/>
				</application>
			</manifest>
			
		]]></manifestAdditions>
    </android>
```
처럼 해줄것!!
```
<activity 
android:name="com.dialog.ImagePickerActivity"
android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|fontScale"/>
```
이부분처럼 Activity가 추가가되어 있지 않다면 Intent를 생성할때 해당 Activity를 찾을 수가 없는것같음!!