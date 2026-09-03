Day 1:
Ubuntu Server VM (20.04 or 22.04 LTS Server)
Ip address : 10.0.2.15
Web dashboard http://10.0.2.15:8080
username:Gio
Password: ****
 Git clone https://github.com/thiagoralves/OpenPLC_v3.git
Basically in order for me to build this oxygen supply line I have to build it from scratch using open source programmable logic controls(Ladder logic) . The git repository is the one we need as it has everything we need as a blank foundation(think of an industrial controller but on a vm), an editor to write our own logic and a runtime to run the logic. 

(Programmable Logic Controllers: a ruggedized industrial computer designed for automated electro-mechanical processes such as assembly lines, traffic lights or elevators. They function as the brain of automated systems. In this case I will build a plc that controls an oxygen line supply at a hospital)

DAY 2: 
./install.sh linux 
We encountered a problem 
CMake Error at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.5 has been removed from CMake.

This new version of ubuntu has an updated CMAKE that clashes with the file since in the file the CMAKE has instructions to have at least CMAKE 3.5. It was instructed so that ancient CMAKE would not be able to read it but over time the CMAKE 3.5 itself became unreadable as it had a different way of writing,so we have to update the file syntax so it can be processed

(CMAKE is basically a build system generator: a tool that helps compile source code such as the one installed. It assembles all the code files into the order that it intended to compile by and builds the instructions for it)

Find ~/OpenPlC_v3 -name “CMakeLists.txt” | xargs grep -1 “cmake_minimum_requirement” 2>/dev/null

Problem was found in two files 
 /home/gio/OpenPlC_v3/utils/dnp3_src/CMakeLists.txt 
/home/gio/OpenPlc_v3/utils/glue_generator_src/CMakeLists.txt 

cat /home/gio/OpenPlc_v3/utils/dnp3_src/CMakeLists.txt | head -5
“cmake_minimum_required (VERSION 2.8)

project (opendnp3)
set(OPENDNP3_MAJOR_VERSION 2)
set(OPENDNP3_MINOR_VERSION 2)” 
As seen here the version was 2.8 which is below 3.5 


 The fix below 

sed -i 's/cmake_minimum_required (VERSION 2.8)/cmake_minimum_required(VERSION 3.5)/' /home/gio/OpenPlc_v3/utils/dnp3_src/CMakeLists.txt


Fix below for second file 
sed -i 's/cmake_minimum_required(VERSION 3.0.0)/cmake_minimum_required(VERSION 3.5)/' /home/gio/OpenPlc_v3/utils/glue_generator_src/CMakeLists.txt

To check for both head -5 and u see if it updated 



Finally ./install.sh Linux 
Downloaded 


