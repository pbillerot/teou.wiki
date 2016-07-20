
#### MainActivity.java

````java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ...
    FloatingActionButton fab_teou = (FloatingActionButton) findViewById(R.id.fab_teou);
    fab_teou.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            showInputDialogTelephone();
        }
    });
}
````

#### layout/activity_main.xml
````xml
<android.support.design.widget.FloatingActionButton
    android:id="@+id/fab_teou"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="bottom|end"
    android:layout_margin="@dimen/fab_margin"
    android:src="@drawable/ic_call_white_24dp"/>

````

