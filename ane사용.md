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
  
###안드로이드에서 이미지파일을 저장하게 될경우!!
안드로이드 내부에 이미지파일을 저장하게 되는경우 갤러리에서 바로 보이지 않는 경우가 있다.  
이는 안드로이드에서 사용자가 가지고있는 리소스파일을 디비화를해서 저장을 하는상황때문에 생기는것(이 때 해당파일의 정보 및 썸네일까지도 같이 가지고있음)  
결국 파일이추가되어도 갤러리의 경우 디비정보를 바탕으로 화면이 구성이되기때문에 디비에 새로운 이미지파일에대한 정보를 추가해줘야함  
코드는 아래에  
```
_context.getActivity().sendBroadcast(new Intent(Intent.ACTION_MEDIA_SCANNER_SCAN_FILE, Uri.fromFile(File)));
```
간단하게 이런 한줄만 추가해주면 모든문제가 해결!!