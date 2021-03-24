<!--

## How create basic face detection app

On this page I teach how to implement pidroid to perform facial, pupil and landmark detection on a Bitmap image and draw the result.

On this page it is understood that the pidroid module is already implemented in the application. If the module has not been implemented, please go to README.md and follow the instructions.

## Create your activity

To begin, we will create an XML file called activity_image.xml and add the following content:


```xml

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">


   <ImageView
        android:id="@+id/photo"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:adjustViewBounds="true"
        android:keepScreenOn="true"
        app:srcCompat="@drawable/tonystark"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintBottom_toBottomOf="parent">

    </ImageView>

</androidx.constraintlayout.widget.ConstraintLayout>

```

This layout only shows an image of Tony Stark, on which the face detection will be performed. The image is as follows:

<img src="https://raw.githubusercontent.com/Suaro/pidroid/master/imagesample/src/main/res/drawable/tonystark.jpg" alt="Tony Stark" width="400"/>


On the other hand, we create the activity that will only show the layout:

```kotlin
class ImageActivity : AppCompatActivity() {

    private lateinit var imageTest: ImageView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_image)
    }

    override fun onPause() {
        super.onPause()
    }

    override fun onResume() {
        super.onResume()
    }

    override fun onDestroy() {
        super.onDestroy()
    }

}

```

## Add Pidroid face detection

To make the detection on Tony Stark's image, we will need to instantiate the layout image, obtain the bitmap and send it to Pidroid.

For this, we first need to start Pidroid, so we add the following function:

```kotlin
 private fun setupNative() {
    val pidroidConfig = PidroidConfig()
    Pidroid.setup(this, pidroidConfig)
 }
```

Now we modify the onCreate function, instantiate the image and call the setupNative function
-->
In progress..