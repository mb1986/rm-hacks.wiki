# To Sleep

<section>

[rM Hacks Documentation](rM-Hacks-Documentation-0.0.10) &#x21D2; [Feature of the day](Feature-of-the-day) &#x21D2; [To Sleep](To-Sleep-0.0.10)

This page notes some observations about the sleep-related features of rM Hacks.

  * [Light Sleep Gesture](#light-sleep-gesture)
  * [Light Sleep Banner](#light-sleep-banner)
  * [Transparent Sleep Screen](#transparent-sleep-screen)
  * [Security](#security)

</section>

## Light Sleep Gesture

With rM Hacks, you can enable sleep mode by swiping up from the top of the screen.

![Gesture to put the device into sleep mode, one finger up near top](https://github.com/mb1986/rm-hacks/assets/154367947/15bde7fb-a04f-4b5c-80c6-dda0014205ff)

In the reMarkable Settings &#x21D2; Security settings, you can select Light sleep vs. the default sleep mode.

The difference is that in light sleep, the contents of the page will stay visible when the tablet goes to sleep.

The rM Hacks light sleep gesture is a marked benefit, since reMarkable does not provide a way to enable light sleep (it is only triggered by Auto sleep).

## Light Sleep Banner

When light sleep mode is triggered (either with the gesture or with Auto sleep) the default light sleep banner appears.

![Default sleep mode banner](https://github.com/mb1986/rm-hacks/assets/154367947/bb8f99f1-3966-4c10-a375-f2f09678c021)

Since this blocks the upper part of the page contents, rM Hacks provides a more minimal light sleep banner.

![Replaced sleep-mode banner with ...zzZ](https://github.com/mb1986/rm-hacks/assets/154367947/1b939d20-e81a-4fda-828c-04ea68588037)

## Transparent Sleep Screen

Finally, rM Hacks provides another way to enable sleep and still see the contents of the page: Transparent Sleep Screen.

To take advantage of this feature, you will need to replace the sleep screen on your tablet with a transparent png image.

There are many ways to create such an image, but this example shows an ImageMagick convert command:

```
convert -size 1404x1872 xc:none -gravity northeast -font Helvetica-Bold -pointsize 36 -fill black -annotate +5+5 '...zzZ' -gravity southeast -annotate +5+5 '...zzZ' -gravity east -annotate +5+5 '...zzZ' suspended.png
```

Once you have an image, you will use your favorite template updating program to upload it to your tablet.

Finally, when sleep mode is triggered, e.g., by pressing the power button, this transparent png will display, and the page contents will be visible in the background.

In this example, the page's template is showing.

![Transparent Sleep Screen](https://github.com/mb1986/rm-hacks/assets/154367947/cbb4f9c5-228c-4db5-85ef-d7367e9710ec)

In landscape mode, only the center portion of the sleep screen displays, which is why I added '...zzZ' multiple times in the above convert command.

![Transparent Sleep Screen, landscape](https://github.com/mb1986/rm-hacks/assets/154367947/7caa0386-a672-4e88-a6f7-a8d769ab4ee4)

## Security

Keep in mind that since the contents of the page will be visible when the tablet goes to sleep, you will need to take steps to prevent sensitive information from being accidentally exposed.

One step, of course, is not to enable light sleep and not to upload a transparent sleep screen.  But if you like those features, just be sure you don't have sensitive information visible when you put your table to sleep.

