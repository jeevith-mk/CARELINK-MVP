# CARELINK-MVP
<<<<<<< HEAD
this project focus o build a prototype of a idea carelink
# Day 1 Practice
```
String? heartRateClassification(double heartRate) {
  if (heartRate >= 0 && heartRate < 60) {
    return "low";
  } else if (heartRate >= 60 && heartRate <= 100) {
    return "normal";
  } else if (heartRate > 100 && heartRate <= 300) {
    return "high";
  } else {
    return null;
  }
}

void main() {
  List<double> values = [40, 20, 50, 22.2, 80, 8, 80.25, -85, 856, 142, 59,60,101,100];
  for (double item in values) {
    print("$item : ${heartRateClassification(item) ?? "invalid"}");
  }
}
```
=======
this project focus on building a prototype of a idea  the "carelink"
>>>>>>> 41c288d81810885d30987aff65d21f36faafed88
