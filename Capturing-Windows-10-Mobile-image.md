# Prerequisites
1. Unlocked by WPInternals phone with last Windows 10 Mobile installed
# Steps
1. Switch your phone to Mass Storage Mode
2. Open `cmd` with administrator privileges
3. Run `dism /Capture-Image /ImageFile:"C:\mobile.wim" /CaptureDir:I:\ /Name:"Windows 10 mobile"`

Where
* `C:\mobile.wim` is path for saving our image
* `I:\` is disk named MainOS with your phone OS