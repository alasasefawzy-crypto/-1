package com.example.fouzimousepro

import android.os.Bundle
import android.graphics.Color
import android.view.Gravity
import android.view.View
import android.widget.*
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private lateinit var main: LinearLayout

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        window.statusBarColor = Color.rgb(12, 15, 24)
        window.navigationBarColor = Color.BLACK

        main = LinearLayout(this)
        main.orientation = LinearLayout.VERTICAL
        main.setPadding(20, 25, 20, 20)
        main.setBackgroundColor(Color.rgb(12, 15, 24))

        val title = TextView(this)
        title.text = "FOUZI MOUSE PRO"
        title.textSize = 27f
        title.setTextColor(Color.WHITE)
        title.gravity = Gravity.CENTER
        main.addView(title)

        addLabel("GAMING CONTROL PANEL")

        addButton("KEYBOARD MAPPING") {
            showMessage("Keyboard Mapping")
        }

        addButton("MOUSE SETTINGS") {
            showMouseSettings()
        }

        addButton("SENSITIVITY SETTINGS") {
            showSensitivity()
        }

        addButton("DPI SETTINGS") {
            showDpi()
        }

        addButton("PROFILES") {
            showMessage("Profiles")
        }

        addButton("START CONTROL") {
            showMessage("Control service is not connected yet")
        }

        setContentView(main)
    }

    private fun addLabel(text: String) {
        val label = TextView(this)
        label.text = text
        label.textSize = 15f
        label.setTextColor(Color.LTGRAY)
        label.gravity = Gravity.CENTER
        label.setPadding(0, 30, 0, 20)
        main.addView(label)
    }

    private fun addButton(
        text: String,
        action: () -> Unit
    ) {
        val button = Button(this)
        button.text = text
        button.setTextColor(Color.WHITE)
        button.setBackgroundColor(Color.rgb(35, 65, 110))

        val params = LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT,
            65
        )
        params.setMargins(0, 7, 0, 7)

        main.addView(button, params)
        button.setOnClickListener { action() }
    }

    private fun showMouseSettings() {
        val box = LinearLayout(this)
        box.orientation = LinearLayout.VERTICAL
        box.setPadding(25, 20, 25, 20)

        addSlider(box, "Mouse X", 100)
        addSlider(box, "Mouse Y", 100)
        addSlider(box, "Mouse Acceleration", 50)

        AlertDialogHelper.show(this, "MOUSE SETTINGS", box)
    }

    private fun showSensitivity() {
        val box = LinearLayout(this)
        box.orientation = LinearLayout.VERTICAL
        box.setPadding(25, 20, 25, 20)

        listOf(
            "General",
            "Red Dot",
            "2X Scope",
            "4X Scope",
            "Sniper Scope",
            "Free Look"
        ).forEach {
            addSlider(box, it, 100)
        }

        AlertDialogHelper.show(this, "SENSITIVITY", box)
    }

    private fun showDpi() {
        val box = LinearLayout(this)
        box.orientation = LinearLayout.VERTICAL
        box.setPadding(25, 20, 25, 20)
        addSlider(box, "Mouse DPI", 800)
        AlertDialogHelper.show(this, "DPI SETTINGS", box)
    }

    private fun addSlider(
        box: LinearLayout,
        name: String,
        initial: Int
    ) {
        val label = TextView(this)
        label.text = "$name: $initial"
        label.setTextColor(Color.BLACK)
        box.addView(label)

        val slider = SeekBar(this)
        slider.max = 1600
        slider.progress = initial

        slider.setOnSeekBarChangeListener(
            object : SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(
                    seekBar: SeekBar?,
                    value: Int,
                    fromUser: Boolean
                ) {
                    label.text = "$name: $value"
                }

                override fun onStartTrackingTouch(
                    seekBar: SeekBar?
                ) {}

                override fun onStopTrackingTouch(
                    seekBar: SeekBar?
                ) {}
            }
        )

        box.addView(slider)
    }

    private fun showMessage(message: String) {
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
    }
}

object AlertDialogHelper {
    fun show(
        activity: AppCompatActivity,
        title: String,
        content: LinearLayout
    ) {
        android.app.AlertDialog.Builder(activity)
            .setTitle(title)
            .setView(content)
            .setPositiveButton("SAVE", null)
            .show()
    }
}
