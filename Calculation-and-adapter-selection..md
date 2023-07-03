### PILL DISPENSING.
   
   Assume control arm weight =5 g   
     
        Assume tablet weight=2 g
            15 tablets =2*15=30 g    
                                                                                                                   
 
    Total load on servo motor:
       foam pusher=1/4*pi*7*7*1
                  =38.5 g                                                                                                                                     
            weight=mass *density
                  =38.5*0.42
                  =16.17 g

      total weight=30+5+16.17
                  =51.17 g
                  =0.051 kg
             Force=C.F * mass * gravitational force
                  =0.1 *0.051 *9.8
                  =0.050 kg
                  =0.050*9.8
                  =0.5 N

            torque= F *r
                  =0.5*0.023*1.5
                  =0.01725 N-m
                  =0.01725/0.098
                  =0.176 kg-cm

### FOR DETTOL 

    Assume wire weight=10 g
     Assume cap weight=20 g
            Assume Arm=10 g
          Total weight=20+10+10
                      =40 g
                      =0.04 kg
     Force=C.F*m*g
          =0.2×0.04×9.8
          =0.079 kg
          =0.079×9.8
          =0.768 N
       Torque=F×r
             =0.77×0.023×1.5
             =0.0265
             =0.0265/0.098
       Torque=0.2710 kg-cm


### FOR COTTON.
                Assume Arm=10 g
                Arm connector :
                     Volume=7×3×3
                           =63 g
                     Weight=51×0.42
                           =26.42 g
         One cotton bindle =7×2×2
                           =28 g
                           =28×1.54
                           =43.12 g
      Five cotton bindle =5×43.12
                         =215.6 g
             Total weight=215.6+26.42
                         =242 g=0.0242 kg
             Force=C.F *m*g
                  =0.1×0.242×9.8
                  =0.237×9.8 kg
                  =2.32 N
            Torque=F×r
                  = 2 .32×0.023×1.5
                  =0.08
                  =0.08/0.098
                  =0.81 kg-cm

### FOR CONVEYOR BELT.
    Assumption belt weight=50 g
            Density of PVC=1.38 g/cm^3

        Cylindrical shaft:    
         radius=1.5 cm
          Height=10 cm
          Volume=pi*r^2×h
                =3.14*(1.5)^2*10
                =70.65 cm^3
            Mass=Volume × density of PVC
                =70.65*1.38 kg/cm^3
                =97.59 g
                =0.097 kg
        2(TWO) shafts=2×0.097
                     =0.0195 kg
                Total=0.195+50
                     =0.245 kg
                Force=C.F *m*g
                     =0.2×0.245×9.8
                     =0.4803×9.8
                     =4.7 N
               Torque=F×r
                     =4.7×0.015×1.5
                     =0.10575
                     =0.10575/0.098
                     =1.07 kg-cm

### POWER CALCULATION:
     
|5v|Quantity| Current| Total     |
|--|--------|--------|-----------|
|Arduino mega 2560|1|400 mA|400*1.2=4800mA                      =0.48 A|
|Servo motor (SG90S)|3|270 mA| 220 *3 *1.2=792 mA                   =0.792 A|
 
  v=5V

  I= 0.0.48+0.792=1.272A

  P=V*I

   =5*1.272
   =6.36 W

|12v|Quantity| Current| Total     |
|---|--------|--------|-----------|
|DC motor|1|300 mA|300*1*1.2=360 mA        =0.360A|

   v=12 V

   I=0.360A

   P=12*0.360

    =4.32 W

  * We use 5v ,2A adapter for servo motors(SG90s)and 12v,1A adapter for Dc motor.

