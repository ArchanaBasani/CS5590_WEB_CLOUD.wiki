**# Question**
****<br>****
****Create an android application having following features:****
****<br>****
****1.Storage:Use either firebase or open SQLite or file storage<br>****
****2.Service:Use either Location or Sensors or Media etc...<br>****
****3.API:Use any of the Machine Learning/ Social Media related API<br>****
****4.Layout:Grid Layout<br>****
****5.UI/UX DesignThe app should have a good UI/UX  <br>****
**# Answer**
**In order to store data into SQLLite, created a class "RecordData" to hold the data.**
**`public class RecordData {**
    **String text;**

    **public RecordData(String text) {**
        **this.text = text;**
    **}**

    **public String getText() {**
        **return this.text;**
    **}**

    **public void setText(String text) {**
       **this.text = text;**
    **}**
**}`**
**This class will hold data for text as string .**

**In order to insert/delete/retrieve RecordData object into/from SQLite,created class "DBHelper" to perform database creation, table creation, data deletion, data selection, and data insertion.**

**Here is the onCreate function that is creating the database when we created the DBHelper object (extended SQLiteOpenHelper)**

**`public void onCreate(SQLiteDatabase db) {**
    **String CREATE_CONTACTS_TABLE = "CREATE TABLE " + TABLE_NAME + "(" + TEXT_COLUMN + " TEXT)";**
    **db.execSQL(CREATE_CONTACTS_TABLE);**
**}`**

**Adding record into the database, We want to keep the last record of the user input, so we delete all records from the table before we insert the new record into the database.**

**`void addRecord(RecordData data) {**
    **SQLiteDatabase db = this.getWritableDatabase();**
    **db.execSQL("DELETE FROM " + TABLE_NAME);**
    **ContentValues values = new ContentValues();**
    **values.put(TEXT_COLUMN, data.getText());**
    **db.insert(TABLE_NAME, null, values);**
    **db.close();**
**}`**

**In the main class,  created a wrapper function saveData(View view) for perform data insertion:**

**`public void saveData(View view) {**
    **DBHelper db = new DBHelper(this);**
    **String data = etInput.getText().toString();**
    **if (data.length() != 0) {**
        **db.addRecord(new RecordData(data));**
        **etInput.setText("");**
        **Toast.makeText(getApplicationContext(), "Completed", Toast.LENGTH_LONG).show();**
    **} else {**
        **Toast.makeText(getApplicationContext(), "Empty data", Toast.LENGTH_LONG).show();**
    **}**
**}`**

**# Application<br>**
**Initial Page of the Application , Grid view layout is being displayed in the initial page.<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/first%20screen%20grid%20layout.jpg?raw=true)**
**<br>**
**## FaceTracker - Machine learning API**
**This program use the camera sensor  and internal API to detect the location of eyes on a face.<br>**
**This API detects both eyes open and smiling. Both of these two classifications rely on the landmark detection.<br>**
**Here is the code for getting the location of eyes and calculate the happiness <br>**
**`float x = translateX(face.getPosition().x + face.getWidth() / 2);**
**float y = translateY(face.getPosition().y + face.getHeight() / 2);**
**canvas.drawCircle(x, y, FACE_POSITION_RADIUS, mFacePositionPaint);**
**canvas.drawText("id: " + mFaceId, x + ID_X_OFFSET, y + ID_Y_OFFSET, mIdPaint);**
**canvas.drawText("happiness: " + String.format("%.2f", face.getIsSmilingProbability()), x - ID_X_OFFSET, y - ID_Y_OFFSET, mIdPaint);**
**canvas.drawText("right eye: " + String.format("%.2f", face.getIsRightEyeOpenProbability()), x + ID_X_OFFSET * 2, y + ID_Y_OFFSET * 2, mIdPaint);**
**canvas.drawText("left eye: " + String.format("%.2f", face.getIsLeftEyeOpenProbability()), x - ID_X_OFFSET*2, y - ID_Y_OFFSET*2, mIdPaint);`<br>**
**Initial photo without a smile, so the value of happiness is very low (0.08)**
**<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/face%20tracker%20with%20less%20happiness.jpg?raw=true)**
**<br>**
**Photo with smile , so the value of happiness is very high (0.98)<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/face%20tracker%20with%20%20high%20happiness.jpg?raw=true)<br>**
**Photo with different smile, So the value of happiness is medium (0.64) <br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/face%20tracker%20with%20medium%20happiness.jpg?raw=true)**
**<br>**
**To show the square box around the face, here is the code:**
**`float xOffset = scaleX(face.getWidth() / 2.0f);**
**float yOffset = scaleY(face.getHeight() / 2.0f);**
**float left = x - xOffset;**
**float top = y - yOffset;**
**float right = x + xOffset;**
**float bottom = y + yOffset;**
**canvas.drawRect(left, top, right, bottom, mBoxPaint);`**
**<br>**
**## Speech To text and Text To Speech (Service)**
**User can use typing and speech-to-text (STT button) to provide input  and then use text-to-speech (TTS button) to hear the speech.<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/intial%20screen%20of%20tts%20and%20sst.jpg?raw=true) <br>**
****Screen of speech to text ****
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/speech%20to%20text.jpeg?raw=true) <br>**
**** output of Speech to text **<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/specch%20to%20text%20output%201.jpg?raw=true)<br>**
****Empty Data **<br>**
**User will not be able to use TTS or save on the empty data. A toast message will pop up if user tries to do so.<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/empty.jpeg?raw=true)<br>**

**** Text To speech ****
**User loads the data typing or STT, user will be able to hear the content of this text with TTS button or save this text to the SQLite with Save button.<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/tts1.jpeg?raw=true) <br>**
**User clicks on Save button to save the data, a confirmation message from Toast will pop up.**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/save.jpeg?raw=true)**
**<br>**
**User saved the data, when user clicks on the button "GET LAST RECORD", we get the last saved data.<br>**
**![](https://github.com/ArchanaBasani/CS5590_WEB_CLOUD/blob/master/Lab%20Assignments/Assignment%204/Documentation/get%20record%20last.jpg?raw=true)**


