== Introduction ==

Goal of this small code project in C# is to extract red roses from the image and count them. I tried to extend it a little bit and create GUI where you could upload random image of intrest and extract objects of intrest from picture, setting HUE, saturation, luminance and object size values.
== 
Code of interest ==

Core of the project is Analyzer class with FindObjects method.

I tried first to create RGB filter, but for given image it did not yield satisfactory results, so i tried with HSL filter and it worked much better.


{{{
#!c#

            // HSL filter
            HSLFiltering filter = new HSLFiltering();

            // Passing color attributes of objects we want to extract to our HSL filter
            filter.Hue = new IntRange(hueMin, hueMax);
            filter.Saturation = new Range(saturationMin, saturationMax);
            filter.Luminance = new Range(luminanceMin, luminanceMax);
}}}


We then apply filter to image and extract blobs. This is convinient to count and manipulate extracted objects and not just having one image.

{{{
#!c#


            filter.ApplyInPlace(image);
}}}

Set width and height of blobs. 

{{{
#!c#

            BlobCounterBase bc = new BlobCounter();
            bc.FilterBlobs = true;
            bc.MinWidth = blobWidth;
            bc.MinHeight = blobHeight;
            bc.ObjectsOrder = ObjectsOrder.Size;

            Bitmap redBlobs = image;
            bc.ProcessImage(redBlobs);
}}}

After proccesing bitmap, we can extract blobs. count them or manipulete in some way.

{{{
#!c#

            Blob[] blobs = bc.GetObjectsInformation();
            bc.ExtractBlobsImage(redBlobs, blobs[0], true);

            Merge roses = new Merge();
            Bitmap resultImage = blobs[0].Image.ToManagedImage();

            for (int j = 1; j < blobs.Length; j++)
            {
                bc.ExtractBlobsImage(redBlobs, blobs[j], true);
                roses.OverlayImage = blobs[j].Image.ToManagedImage();
                resultImage = roses.Apply(resultImage);
            }

           return resultImage;
}}}

== GUI ==

In graphical user interface we can set HUE, saturation, luminance and object size values and click on RUN.

{{https://bitbucket.org/repo/oeboje/images/2933627437-gui01.png|gui01.png}}

Then we can check and save result image.

{{https://bitbucket.org/repo/oeboje/images/1215010509-gui02.png|gui02.png}}


== History ==
Version 1.0