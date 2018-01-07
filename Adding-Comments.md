# Commenting inside Java files

It's helpful to insert comments on top of your activity, indicating its purpose.
For e.g, something like below will help:

    
    /**
     * This Activity acts as the launcher activity for 
     * the application
     */
    public class MainActivity extends AppCompatActivity {
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
        }
    }

# Commenting inside layout files

It's helpful to also comment in the layout file indicating the functionality it provides. For e.g, something like below will help:

    <!--
        This layout consists of views that help to navigate to 
        features of the app such as:
        1) sensor layout
        2) water usage 
        3) leak detection
        4) help and feedback
    -->
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:orientation="vertical">
        ............
    </LinearLayout>