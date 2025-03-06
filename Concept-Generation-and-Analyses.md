# Initial Arm Linkage Concepts

## 1/29/2025
### Preliminary Linkages

![408295105-662b1808-5397-41b4-819f-1123b2ad2507](https://github.com/user-attachments/assets/aa40af64-4908-4b59-b9b7-94b86b1783c7)
*Preliminary Linkage designed in SolidWorks*

## 2/4/2025
### Integrating DYNAMIXEL into the Design
Progress has been made on the CAD! See the attached photos. The assembly now uses all ROBOTIS actuators and frames. The servos in the assembly are not specified as they will be in the final assembly as calculations need to be done to ensure that stall torques are not achieved on any servos. The ROBOTIS form factors for the servos are all ROBOTIS 430 dimensions except for the base servo which is 540 dimensions. The overall reach of the arm is now ~655mm, but this can be adjusted by varying the length of the links once more robot kinematics are further validated. The arm as shown in the picture has 6 degrees of freedom, with one degree of freedom reserved for the end effector that is still being developed. Link cross-sections are also yet to be optimized. This will be done in the coming weeks using FEA once the lengths are more final, so we know what types of forces and moments are being experienced by the links on the arm. Note this is Revision B of the CAD; Revision A did exist between the preliminary CAD and RevB but was mostly used to integrate ROBOTIS servos and frames, while RevB is more representative of our project objectives. --Ishan

![409877646-3b2c168e-9bb8-4743-acd5-a539ca30f30f](https://github.com/user-attachments/assets/6d558d30-7145-4b3d-a65b-175cc3910da3)
*Robotic Arm RevB*

![409878125-de68abb7-bbc5-42ca-8475-54eb8ce5b5d1](https://github.com/user-attachments/assets/b0d11526-397e-4f21-b2c0-41dd2083999e)
*Overall Arm Reach at Current Revision*

# Concept Revisions and Component Analyses

## 2/10/2025
More progress has been made on the CAD (RevC) as we are finalizing the selection of the Dynamixel X servos being used in our arm. We were having trouble balancing the 7DOF functionality desire with the budget we are targeting and as such have changed some of the servos used. Previously, all of the servos were from the XM line, but we had to change this to incorporating servos from the XC, XM, and XL lines to balance our cost and functionality requirements. We also changed the last servo in the linkage from two separate servos to a single 2-axis XC-430 servo to save both cost and weight at the end of the linkage. An updated CAD model can be seen below. The pink servos are XC-430, the green servo is XM-430, the orange is XL-430, and the light blue is the 2-axis 2XL-430. Additionally, we have uploaded a copy of our project problem definition presentation to the site to be viewed! --Ishan

![411817912-4f914cf7-e202-4953-8d55-91a6a3bd2d4a](https://github.com/user-attachments/assets/ee60a7b1-0cf9-4f40-880f-10c003e7f1af)
*Robotic Arm RevC*

![412097858-797dac44-ca3c-487c-af4b-aa5b8782c256](https://github.com/user-attachments/assets/da6e3448-1479-4aa2-bd46-9b9d54e26f0a)
*Dynamixel X Servo Decision Matrix*

# 2/20/2025

### End-Effector Bracket FEA

FEA on our custom end effector brackets has been completed. We were discussing manufacturing materials for custom components and had considered either 1060 Aluminum or ABS plastic. The project's intention is to design the robot for at-home manufacturing as well as mass production, and thus want to emphasize additive manufacturing technologies. However, we were concerned that certain connecting components may need a stronger aluminum material to handle the loads. However, the simulation results show that a simple ABS plastic is structurally sound even under a 2X scaled load. In the simulation, the bracket assembly is subjected to a 12 N force acting on the four bracket screw holes. Using aluminum, the maximum displacement is only 0.00063 mm, and for ABS the maximum displacement is 0.022955 mm. Such a small displacement, even using ABS, has proven that using ABS plastic is sufficient for our custom bracket. --Noah

![415406191-60c3b263-fe6d-4e85-9054-56020f516c4a](https://github.com/user-attachments/assets/26545c99-dd7e-45da-91a0-b8f3f6991441)
*Displacement Results of Bracket Assembly using ABS*

![415406462-fdde9bb3-f93c-4a47-a646-2ab9a32d5dcc](https://github.com/user-attachments/assets/224ccc78-3ab6-4b2c-947d-71c27380bc3d)
*Displacement Results of Bracket Assembly using 1060 Aluminum*

### Arm Base
More progress has been made on the CAD, mainly on the base design - changing it from a simple circular plate to a more realistic final design. See the picture below. --Ishan

![415394634-08d850e3-d082-4446-bb39-771a2fc63d10](https://github.com/user-attachments/assets/6a5970bc-76de-41f0-bb2c-5745ff18ce79)
*New Base first Revision - Packaging of RB-150 and Base Servo, Holes for Bolting/Clamping*

*** Arm Linkage FEA
Finite element analysis (FEA) work has begun to optimize the shape of the linkage arms to resist bending, I have also attached a few images of FEA results for the original linkage arm cross section seen in the previous CAD models as well as one for an H-Beam. More shape iterations are currently in progress.


![415395587-1798d9d4-c846-47d8-9939-0e955c9f081e](https://github.com/user-attachments/assets/00532229-75f1-42b0-b900-6c00e3b8befc)
*Original Cross Section FEA Displacement with 2N Point Force Applied*

![415395147-c0dae856-4a53-4b73-aecc-f96dd9aa1642](https://github.com/user-attachments/assets/36f9c071-0df7-4a55-8f33-092e0cd4c277)
*H-Beam FEA Displacement Results with 2N Point Force Applied*

## 2/27/2025
### Individual Component Analyses and Project Poster
This week was focused on each of our team members completing an individual component analysis for a part in the robotic arm. All of these analysis reports are uploaded to this repository to be viewed. These analyses helped justify the design decisions made in our engineering design process.

Additionally, we made our project poster to be shown at our school's Winter Design Review on March 13th. This poster summarizes the project and has also been uploaded to this repository.

![Anteater Dynamics Poster](https://github.com/user-attachments/assets/176d1f63-bb1b-4136-bcdd-5c3a7435b8c9)
*Design Review Poster [(Please click here for a better resolution)](https://github.com/ishan-malik-25/AnteaterDynamics/blob/main/Anteater%20Dynamics%20Poster.pdf)*




