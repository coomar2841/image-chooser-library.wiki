#### Image Chooser
* For choosing an image - Single image
<pre>
ImageChooserManager imageChooserManager = new ImageChooserManager(this, ChooserType.REQUEST_PICK_PICTURE);
imageChooserManager.setImageChooserListener(new ImageChooserListener(){
         @Override
         public void onImageChosen(final ChosenImage image) {
               // Do something
         }
 
         @Override
         public void onError(final String reason){
               // Do something
         }

         @Override
         public void onImagesChosen(final ChosenImages images){
               // Do something
         }
});
</pre>
For triggering multiple selection:
<pre>
    Bundle extras = new Bundle();
    extras.putBoolean(Intent.EXTRA_ALLOW_MULTIPLE, true);
    imageChooserManager.setExtras(extras);
</pre>
* For taking a snap using the device's camera
<pre>
ImageChooserManager imageChooserManager = new ImageChooserManager(this, ChooserType.REQUEST_CAPTURE_PICTURE);
imageChooserManager.setImageChooserListener(new ImageChooserListener(){
         @Override
         public void onImageChosen(final ChosenImage image) {
               // Do something
         }
 
         @Override
         public void onError(final String reason){
               // Do something
         }

         @Override
         public void onImagesChosen(final ChosenImages images){
               // Do nothing
         }
});
</pre>