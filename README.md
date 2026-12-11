# Exp-6-Waveform-Generation-using-TMS320C6745-Processor

# AIM: 
          
  To generate following waveforms using-TMS320C6745-Processor
  a.Triangular Waveform
  b. Sawtooth waveform
  c. Square Waveform

# Software REQUIRED: 

  PC Installed with CC V4
CCS v4
TMS320C6745 KIT
USB Cable
5V Adapter

# Procedure for build a project on wave generation using TMS320C6745 DSP

1. Open Code Composer Studio V4.
2. Create a new workspace.
3. Select File → New → CCS Project.
4. Enter the project name and select C6000 project type.
5. Select Generic TMS320C6745 as the device.
6. Select the C source file and enter the program.
7. Add the Common, GEL and Library folders.
8. Add the required linker file.
9. Configure the target processor and include paths.
10. Create the target configuration file (.ccxml).
11. Select Texas Instruments XDS100 V1 USB Emulator and TMS320C6745.
12. Rebuild the project.
13. Connect the USB cable and 5V adapter to the DSP kit.
14. Select Target → Debug Active Project.
15. Run the program and halt after sample generation.
16. Select Tools → Graph → Single Time.
17. Set the acquisition buffer size to 500, index increment to 1 and start address to 0xC0000000.
18. Set display data size to 500 and click OK.


# Program for Triangualar wave generation using TMS320C6745 DSP
```C

void main()
{
    int *Triangle;
    int i, j, k;

    Triangle = (int *)0xC0000000;

    for(k=0;k<5;k++)
    {
        for(i=0;i<50;i++)
        {
            *Triangle++ = i;
        }

        for(i=49;i>=0;i--)
        {
            *Triangle++ = i;
        }
    }

    while(1);
}
```



# Program for Sawtooth wave generation using TMS320C6745 DSP
```C

void main()
{
    int *Sawtooth;
    int i, k;

    Sawtooth = (int *)0xC0000000;

    for(k=0;k<5;k++)
    {
        for(i=0;i<100;i++)
        {
            *Sawtooth++ = i;
        }
    }

    while(1);
}
```


# Program for Square wave generation using TMS320C6745 DSP

```C

void main()
{
    int *Square;
    int i, k;

    Square = (int *)0xC0000000;

    for(k=0;k<5;k++)
    {
        for(i=0;i<50;i++)
        {
            *Square++ = 100;
        }

        for(i=0;i<50;i++)
        {
            *Square++ = 0;
        }
    }

    while(1);
}
```
# OUTPUT
#1. Triangular Waveform

<img width="915" height="487" alt="image" src="https://github.com/user-attachments/assets/74141046-abb7-4c09-baac-fb0c7d9f958e" />

#2. Sawtooth Waveform

<img width="931" height="486" alt="image" src="https://github.com/user-attachments/assets/51a654d7-8f27-4053-8e9c-968f4a948c22" />

#3. Square Waveform

<img width="930" height="513" alt="image" src="https://github.com/user-attachments/assets/eac64a01-cebd-4b8d-804f-1e511c347ae1" />


# RESULT

Thus, Triangular, Sawtooth and Square waveforms were successfully generated using the TMS320C6745 DSP processor, and the samples were stored at memory location 0xC0000000.
