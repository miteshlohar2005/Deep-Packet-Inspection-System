1. Project ko Build / Compile karne ke liye: (Agar aapne code mein koi changes kiye hain, toh sabse pehle ye command chalani hogi)

cmd
cmake --build build --config Release
2. Main DPI Engine ko chalane ke liye: (Ye command raw network traffic test_dpi.pcap ko process karegi aur output.pcap banayegi)

cmd
build\Release\dpi_engine.exe test_dpi.pcap output.pcap
3. Output dekhne ke liye (Command Line mein): (Jo output.pcap file bani hai, usko terminal mein padhne ke liye)

cmd
build\Release\packet_analyzer.exe output.pcap
(Tip: Agar aap sirf shuru ke 10 packets dekhna chahte hain, toh aage 10 laga sakte hain: build\Release\packet_analyzer.exe output.pcap 10)

