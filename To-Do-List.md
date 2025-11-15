(1) SOR: Version 1 used the 'Locked' splat as the 'presentation' of the chosen points and it's supposed to 'set the color' back afterwards - but doesn't . There is now a specific Outlier selection style/color etc   == DONE  👍

(1.1) Ability to lock splats before running the SOR means they participate in the calcs but wont be removed or separated.  When using separated - it does however mean that you have to be on the correct splat when 'unlocking' as while its called [Unlock All], it is only processing the current one. I used [Unlock All Splats]  & use Shift-U as the keyboard shortcut.  ==DONE 👍

(2) SOR: Simons comment about having a the 'filtered' splats just to be a selection is quite easy to do - as it actually 'passes' through that on the way to 'separate'.  So now with the extra room .. Its easy to fit.  When you do the SOR on a selection after the 'filtering' you can manually [Shift-A] to deselect & the filtered splats are still active - so it should work. ==DONE

(3) SOR: Looking through PointNuker the "cluster-based filtering (DBSCAN)"  may be worth a look.  I just provided Warp.Dev with the  PointNuker.py and a link to the Current build of MySuperSplat and explained that I wanted the SOR  & went from there.  It took about 15min to write the initial code & then 1.75 hours to debug/refine.   KEEP ==OPEN  I tried and then gave it away as it was just too slow in this environment. SOR works well so will just use that for now.

(4) SOR: on my slow computer - I have tried some code to 'prevent' the  'Page Unresponsive..' warning being displayed & getting the cursor to change to the 'processing' circle . It works 😎  ==DONE  (but occasionally jumps up 😒) 

(5) SOR: have chatted with Slimbuck about the speed - as its using CPU,  he said they are looking at porting Supersplat to WEBGPU in the future to use the GPU  &  in the meantime suggested use of the "data-processor.ts" file to perform some jobs using gpu shaders.  I tried it with the Ai but it actually took longer and the Ai explained it was to do with moving data CPU->GPU->CPU slows it down.  ==HOLD


(6) SOR: fix the SOR Preview Panel information to make it easier to read/interpret ==DONE

(7) SOR: If nothing selected - 'set' to 'all splats'  and if points selected then  'set' to 'selection only'  ==DONE

(8) MEASUREMENT: Area Calculation now available in latest version:  Uses multiple points to form a polygon & then you add breaklines to form independent surfaces. Each defined surface will report the planarity and the area - if Non-planarity is too high it will report the value & the rms error. Points can be adjusted and report exported to a TXT file ==DONE

(8a) MEASUREMENT Distance now has SCALE capability by measure & providing the real length = DONE

(9) Splatsize for animations & Video export ==DONE

(10) VIS tools Added: Depth + x/y/z colouring  either greyscale or colours (custom colours are capable & a python creator is included) & can be added to timeline = DONE
SAMPLE VIDEO EXPORT: https://github.com/user-attachments/assets/70e843ce-0ef8-4c95-8ad4-884b5ec09a7a

(11) added ability to export 3d Video in TOP/BOTTOM config tested with Oculus3/4XLink == DONE

(12) Added ROLL to camera  so video can be exported with left/right ROLL  == DONE

(13) Added 6 Face Cube Import to View Panel: all 6 files need to be in one folder with;
        const suffixPatterns = {
            posx: ['right', 'posx', 'px', 'pos-x', '+x'],
            negx: ['left', 'negx', 'nx', 'neg-x', '-x'],
            posy: ['top', 'up', 'posy', 'py', 'pos-y', '+y'],
            negy: ['bottom', 'down', 'negy', 'ny', 'neg-y', '-y'],
            posz: ['front', 'forward', 'posz', 'pz', 'pos-z', '+z'],
            negz: ['back', 'backward', 'negz', 'nz', 'neg-z', '-z']
        };
https://jaxry.github.io/panorama-to-cubemap/
