DAY-20

<img width="1917" height="832" alt="Screenshot 2026-12-24 204852" src="https://github.com/user-attachments/assets/1d461209-82b2-4af8-a9ed-54c21c3ce02b" />

<img width="1587" height="751" alt="image" src="https://github.com/user-attachments/assets/5fdda319-9611-4b00-ba82-96141830fca6" />

<img width="1917" height="1045" alt="image" src="https://github.com/user-attachments/assets/b86a6982-346a-4a36-9308-1a501a89045f" />

<img width="1468" height="817" alt="Screenshot 2026-12-27 150925" src="https://github.com/user-attachments/assets/f61f6622-5a32-4edd-83d8-7dc876496212" />

pipeline { 
    agent any 
    stages { 
        stage("Git Checkout") { 
            steps { 
                git branch: 'main', url: 'https://github.com/alivarthyakshaya/workshop_app.git' 
            }
        } //stage1 Git 
        stage("Test ") { 
            steps { 
                sh "mvn clean test" 
            }
        } //stage2 Git 
        stage("Build ") { 
            steps { 
                sh "mvn clean package -DskipTests" 
            } 
        } //stage3 Git 
        stage("Docker image ") {
            steps { 
                sh "docker build -t workshop_app:v1 ." 
            } 
        } //stage4 Git 
    } //stages 
} //pipeline


<img width="1852" height="1007" alt="Screenshot 2026-12-27 152051" src="https://github.com/user-attachments/assets/66d5c490-032a-420d-a9f3-12e3452f7ade" />

<img width="1900" height="798" alt="Screenshot 2026-12-27 152550" src="https://github.com/user-attachments/assets/f7672f25-8251-4bba-84a8-7bbf77e69cf6" />

<img width="1912" height="912" alt="image" src="https://github.com/user-attachments/assets/18af3bad-c8bb-430f-b2a8-361099cccbdb" />

<img width="1911" height="886" alt="Screenshot 2026-12-27 152919" src="https://github.com/user-attachments/assets/45690b3e-95ea-499a-8bb5-9016769b09be" />

<img width="1913" height="877" alt="Screenshot 2026-12-27 153102" src="https://github.com/user-attachments/assets/3e93418f-8143-420e-af71-9fe135b01b25" />

<img width="1907" height="785" alt="Screenshot 2026-12-27 153137" src="https://github.com/user-attachments/assets/acab1c08-438d-4f0b-8e59-dae2caedc1b2" />

<img width="1901" height="1010" alt="image" src="https://github.com/user-attachments/assets/68d76333-d201-4c19-95c5-fad79a7f2269" />

<img width="1900" height="877" alt="Screenshot 2026-12-27 153243" src="https://github.com/user-attachments/assets/da1e858d-6a81-4f29-9615-49a1301342f5" />

<img width="1902" height="1095" alt="Screenshot 2026-12-27 154155" src="https://github.com/user-attachments/assets/0185fc7b-d25e-49b9-b457-590b05fa65b7" />

<img width="1917" height="1097" alt="Screenshot 2026-12-27 154217" src="https://github.com/user-attachments/assets/99b8452d-fc03-432f-adc7-ce01c56d4feb" />

<img width="713" height="217" alt="Screenshot 2026-12-27 154225" src="https://github.com/user-attachments/assets/b488d90d-8009-44ee-8235-fe9f48ccc6a4" />

<img width="1902" height="965" alt="image" src="https://github.com/user-attachments/assets/5edaf6fb-2f75-49e2-82a8-246632397b09" />

<img width="1907" height="792" alt="Screenshot 2026-12-27 154508" src="https://github.com/user-attachments/assets/2ffd3e9b-5aa3-4f52-8406-e7ade96c30ec" />

<img width="1900" height="1036" alt="image" src="https://github.com/user-attachments/assets/c1c2c5ad-0df2-4a88-b1a0-03dfd948974d" />

<img width="1782" height="946" alt="Screenshot 2026-12-27 154907" src="https://github.com/user-attachments/assets/214f8f97-c41c-4f70-a963-dfb92138d816" />

<img width="1895" height="787" alt="Screenshot 2026-12-27 154949" src="https://github.com/user-attachments/assets/5be6861f-65fe-4430-8836-12353c5f212d" />

Trouble shooting

<img width="1182" height="1107" alt="Screenshot 2026-12-27 160003" src="https://github.com/user-attachments/assets/18b2ddf2-e065-4184-9ccc-0b421a73c6e8" />

<img width="1331" height="1102" alt="Screenshot 2026-12-27 160014" src="https://github.com/user-attachments/assets/f9f18921-044c-4fba-a24e-f13f56a854b1" />

<img width="1872" height="1105" alt="Screenshot 2026-12-27 160030" src="https://github.com/user-attachments/assets/a709d26c-d2a5-4e14-8cbf-f6715b2264e4" />

<img width="1666" height="957" alt="image" src="https://github.com/user-attachments/assets/560e01d8-9a64-4cfa-95de-9d777946ea4e" />

restart the jenkins

<img width="753" height="177" alt="image" src="https://github.com/user-attachments/assets/c78eec6b-6c45-436d-9b95-683b1f51d862" />

successfull

<img width="1912" height="1007" alt="image" src="https://github.com/user-attachments/assets/79183bc9-878a-4db6-902c-528a1f727754" />

stored inside jenkins workspace

<img width="1891" height="906" alt="image" src="https://github.com/user-attachments/assets/b7b00092-0694-4d06-b3a5-738d2d6c73ad" />




DAY-21

<img width="1902" height="992" alt="Screenshot 2026-12-27 161155" src="https://github.com/user-attachments/assets/cbf39b38-8a93-4125-968a-2686be2440dd" />

<img width="1807" height="963" alt="Screenshot 2026-12-27 161305" src="https://github.com/user-attachments/assets/8dc4eed6-6548-4c39-9cbe-40140352c073" />

<img width="1847" height="972" alt="Screenshot 2026-12-27 161349" src="https://github.com/user-attachments/assets/7e4f53e8-58da-4b20-ac02-c7b298ddbdc2" />

<img width="1896" height="991" alt="Screenshot 2026-12-27 161433" src="https://github.com/user-attachments/assets/60ebdc05-de89-4ebe-a69f-465802c7bda0" />

<img width="1896" height="1062" alt="Screenshot 2026-12-27 161456" src="https://github.com/user-attachments/assets/b3d511ef-30a4-40d1-a8e8-73fbeb0b8535" />

<img width="1901" height="1002" alt="Screenshot 2026-12-27 161744" src="https://github.com/user-attachments/assets/6915d58b-879e-48e1-99f9-ace22e349412" />

<img width="1905" height="747" alt="image" src="https://github.com/user-attachments/assets/0ce1a0fd-7aea-42a3-91c7-11fcc1b3ac82" />

<img width="432" height="547" alt="Screenshot 2026-12-27 162232" src="https://github.com/user-attachments/assets/d006c8f3-4893-4a10-855d-e7f945bad178" />

<img width="1898" height="1021" alt="Screenshot 2026-12-27 162324" src="https://github.com/user-attachments/assets/1a920cc4-dfa5-46a1-b3a6-01195e98dd56" />

<img width="1897" height="934" alt="Screenshot 2026-12-27 162341" src="https://github.com/user-attachments/assets/f483f2d6-8014-45b1-9d6a-6c320e685b48" />

<img width="1807" height="1017" alt="image" src="https://github.com/user-attachments/assets/bf0f9d62-f682-4b04-8307-e651ac8b736c" />

as the image already exists and to not to get any error we are removing it and build
<img width="1911" height="406" alt="image" src="https://github.com/user-attachments/assets/8891b43e-4357-45c6-b236-914d47d07ec3" />

<img width="1897" height="332" alt="image" src="https://github.com/user-attachments/assets/2bfdf96d-c1b2-4ed7-9572-aa733645afec" />

<img width="1887" height="985" alt="image" src="https://github.com/user-attachments/assets/a7c066cd-bbdd-4882-93fb-6b9d8d794291" />

<img width="1906" height="121" alt="image" src="https://github.com/user-attachments/assets/80844a89-92f8-490a-a25a-73e08205be84" />

<img width="1908" height="1068" alt="image" src="https://github.com/user-attachments/assets/072abeda-2aff-4327-9a46-e023a3de1758" />

<img width="1893" height="1002" alt="image" src="https://github.com/user-attachments/assets/c1e0e623-be86-4d41-9fc3-8da11c8f37d9" />

did some changes and commiting them
<img width="923" height="935" alt="image" src="https://github.com/user-attachments/assets/f0c89480-9089-47c1-8843-15585c525a99" />

<img width="942" height="732" alt="Screenshot 2026-12-27 165858" src="https://github.com/user-attachments/assets/d5d1f60e-4840-4903-a9db-56f89bee0cc7" />

<img width="1897" height="1015" alt="Screenshot 2026-12-27 165932" src="https://github.com/user-attachments/assets/51b9f927-bc37-485a-bdb2-966fbb28059c" />
