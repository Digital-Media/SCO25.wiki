#🐹 Hamster pedometer

When everything is correctly set up, you get an overengineered hamster pedometer!

## What you need
* M5StickC Plus2
* Hall Sensor
* IDE
* Webhosting + Domain
* MySQL
* Cute Hamster + its Wheel

## Setup M5Stick
First setup Arduino IDE. In the Board manager download "M5Stick from M5Stack".
Next, you can choose you Stick in the Board Manager.
Write a simple test script. 


```C
#include <TFT_eSPI.h>

TFT_eSPI tft = TFT_eSPI();

void setup() {
  tft.init();
  tft.setRotation(1);
  tft.fillScreen(TFT_BLACK);

  tft.setTextColor(TFT_WHITE);
  tft.setTextSize(2);
  tft.setCursor(20, 50);
  tft.println("Hello World!");
}

void loop() {
}
```


**Success? Lets go!**

Next you can check out the built in gyro (this was my attempt, but changed it quickly, due to low battery issues. If you want to build the pedometer with the hall sensor, just skip).

When using the internal gyroscope, you can simply glue the Stick with some duct tape into the wheel and count rounds.
I changed to a hall sensor, to power the stick 24/7 through charging cable. The stick can host a html site and you can see how many rounds were made with the wheel.
```C
void setup() {
  auto cfg = M5.config();
  M5.begin(cfg);

  M5.Display.clear();
  M5.Display.setTextSize(2);
  M5.Display.setCursor(10, 40);
  M5.Display.println("Connecting WiFi");

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    M5.Display.print(".");
  }

  M5.Display.clear();
  M5.Display.println("Connected");
  M5.Display.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.begin();

  lastTime = millis();
}

void loop() {
  M5.update();
  server.handleClient();

  // Reset with Button A
  if (M5.BtnA.wasPressed()) {
    rotationCount = 0;
    accumulatedAngle = 0.0f;
  }

  float gx, gy, gz;
  if (M5.Imu.getGyro(&gx, &gy, &gz)) {
    unsigned long now = millis();
    float dt = (now - lastTime) / 1000.0f;
    lastTime = now;

    accumulatedAngle += gz * dt;

    if (fabs(accumulatedAngle) >= 360.0f) {
      rotationCount++;
      accumulatedAngle = 0.0f;
    }
```
**Gyroscope Code**

I thought, thats it, BUT the battery went out after ~3hrs. So i changed to:

## The hall sensor

With the hall sensor, we can power the stick per cable and over go the small battery life.
Connect the sensor and the stick like shown:

 | Wiring Diagram |
|----------------|
| <div align="center"><img src="https://github.com/user-attachments/assets/9e4d8af9-9c70-4fc2-b141-69eae38a98c2" height="230"></div> |

Run a small test script to verify everything works.

## Database

As i wanted to see how much my hamster runs, even when i am not at home, i bought a Hetzner webhostingpackage. 
There we have to make a database. I made it like this:

```SQL
CREATE TABLE hamster_hourly (
  id INT AUTO_INCREMENT PRIMARY KEY,
  total_rounds INT NOT NULL DEFAULT 0,
  daily_rounds INT NOT NULL DEFAULT 0,
  hourly_rounds INT NOT NULL DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

```SQL
CREATE TABLE hamster_current (
  id INT PRIMARY KEY DEFAULT 1,
  total_rounds INT NOT NULL DEFAULT 0,
  daily_rounds INT NOT NULL DEFAULT 0,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

Here we store our daily rounds and hourly rounds.

## Website

On our website we set up a file to receive data from the stick:

```PHP
$type         = $_POST['type'] ?? 'live';
$total_rounds = (int)($_POST['total_rounds'] ?? 0);
$daily_rounds = (int)($_POST['daily_rounds'] ?? 0);
$hourly_rounds = (int)($_POST['hourly_rounds'] ?? 0);
```
**Parse the values**

You get two different "values" hourly and live updates.
Live shows the actual rounds, hourly is for the graph.

```PHP
if ($type === 'live') {
        $stmt = $pdo->prepare("
            INSERT INTO hamster_current (id, total_rounds, daily_rounds)
            VALUES (1, ?, ?)
            ON DUPLICATE KEY UPDATE
                total_rounds = VALUES(total_rounds),
                daily_rounds = VALUES(daily_rounds)
        ");
        $stmt->execute([$total_rounds, $daily_rounds]);

        echo json_encode(['status' => 'LIVE_OK']);
        exit;
    }

    if ($type === 'hourly') {
        $stmt = $pdo->prepare("
            INSERT INTO hamster_hourly (total_rounds, daily_rounds, hourly_rounds)
            VALUES (?, ?, ?)
        ");
        $stmt->execute([$total_rounds, $daily_rounds, $hourly_rounds]);

        echo json_encode(['status' => 'HOURLY_SAVED']);
        exit;
    }
```
<img width="538" height="443" alt="grafik" src="https://github.com/user-attachments/assets/08393088-5018-41eb-8ba2-17d14b385161" />

**stored values in the db**
(the screenshot is filled with testdata, when it was all in still in progress)

## Frontend

Frontend is PHP and could be more beautiful, but it works.

```PHP
$stmt = $pdo->query("SELECT total_rounds, created_at FROM hamster_hourly ORDER BY id DESC LIMIT 1");
if ($row = $stmt->fetch()) {
    $total_today = (int)$row['total_rounds'];
}

$stmt = $pdo->prepare("
    SELECT
        DATE_FORMAT(created_at, '%m/%d %H:00') as label,
        total_rounds,
        created_at
    FROM hamster_hourly
    WHERE created_at >= ?
    ORDER BY created_at ASC
");
$stmt->execute([$startDate]);
$all_readings = $stmt->fetchAll(PDO::FETCH_ASSOC);


$last_total = 0;
foreach ($all_readings as $reading) {
    $new_rounds = $reading['total_rounds'] - $last_total;
    if ($new_rounds > 0) {
        $daily_data[] = [
            'label' => $reading['label'],
            'rounds' => $new_rounds,
            'hour' => (int)substr($reading['label'], 6)
        ];
    }
    $last_total = $reading['total_rounds'];
}
```
**Catch the rounds from the db**

Well the rest is just HTML inside a PHP file, nothing special so far.
I made a graph to see on one sight if hammy is sporty or not and when his peak times are.
You could go way further and implement things like kcal, distance or other things.
For me it works as it is.
The most learning is how to set up a DB and a Website from 0.
It could also be hosted just locally from the M5Stick itself!

## Screenys

<img  height="405" alt="grafik" src="https://github.com/user-attachments/assets/02112044-a975-4ddb-aa63-b9dd89654806" />

**fully functional board**

<img  height="500" alt="Screenshot 2026-01-29 at 19-52-24 🐹 Hamster Dashboard" src="https://github.com/user-attachments/assets/bc129b93-923d-4733-85c4-a8087de90df0" />

**board without data (just current but not hourly)**

<img width="510" height="320" alt="grafik" src="https://github.com/user-attachments/assets/62f2d72a-35eb-49b1-979a-7f712f52f746" />
**M5Stick professionally mounted on the hamsters cage**

<img width="1349" height="766" alt="grafik" src="https://github.com/user-attachments/assets/dc80b57e-4cb4-4352-9be7-7bea2b69372c" />
**full setup**
I glued a magnet on the backside of the wheel, so everytime a round is made, it counts uo.

Have fun :)