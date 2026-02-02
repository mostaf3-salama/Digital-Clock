Digital Clock Project 🕒

      A digital clock circuit implementation designed to display Hours, Minutes, and Seconds (HH:MM:SS) using standard logic ICs. This project demonstrates the practical application of sequential logic, counters, and timing circuits without the use of a microcontroller (like Arduino), focusing purely on hardware logic design concepts.

📖 Project Overview

      The main objective of this project is to simulate a real-time digital clock. The system utilizes a 555 timer to generate clock pulses (seconds) which drive a cascade of counters to track time.


Course: Logic Design 


Institution: Benha University - Faculty of Computers & Artificial Intelligence (BFCAI) 

🛠️ Components Required

      Timer: 1x 555 Timer IC (configured as an astable multivibrator).
      
      Counters/Decoders: 4026B ICs (Decade counter with 7-segment display output).
      
      Logic Gates: 74HC11 IC (Triple 3-input AND gate) for reset logic.
      
      Display: 6x 7-Segment Displays.
      
      Power: 9V Battery.
      
      Passive Components: Resistors, Capacitors.
      
      Prototyping: Breadboards and Jumper Wires.

⚙️ How It Works
The project operates in three main stages:

1. Pulse Generation (The Heartbeat)
The 555 Timer IC is the core of the clock. It is configured in astable mode to produce a square wave oscillation.

This creates accurate time delays and oscillations.

The circuit is tuned to produce a frequency of 1Hz (1 pulse per second), which acts as the clock signal (CLK) for the seconds counter.

2. Counting Logic (Seconds & Minutes)
The circuit uses 4026B ICs, which are decade counters capable of driving 7-segment displays directly.

Seconds (SS): The first 4026 counts pulses from the 555 timer (0-9). When it overflows, it triggers the tens-digit counter (0-5) .


Reset Logic: Since seconds count from 0 to 59, a reset is required when the count reaches 60. The 74HC11 (AND Gate) detects when the counter reaches "6" (binary 110) in the tens place, resets the seconds to "00", and sends a trigger pulse to the Minutes stage.


Minutes (MM): Operates identically to the seconds stage, incrementing the Hours stage upon reaching 60.

3. Hours Stage (HH)
The hours counters receive their clock pulse from the minutes reset signal.

The logic is designed to count up to 23 (or 12 depending on configuration) and reset back to 00/01 for the next day cycle.

🔌 Circuit Diagram
      The schematic demonstrates the cascading connection of the 4026B ICs. The "Carry Out" (pin 5) or specific segment outputs are used via the AND gates (74HC11) to trigger the next stage or reset the current stage.

👥 Authors

      Mostafa Salama Mahmoud 
      Ahmed Bahaa
