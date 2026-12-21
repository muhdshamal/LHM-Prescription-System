LHM Prescription System  -  Apache NetBeans project (Maven)
===========================================================
Use case implemented: Manage Repeat Prescription (UC-02)

How to open
  1. Apache NetBeans: File > Open Project... and choose the folder LHM-Prescription-System
     (the folder that contains pom.xml). NetBeans needs internet the first time to download JUnit.
  2. Run the demo:  right-click the project > Run  (main class com.lhm.app.Main)
  3. Run the tests: right-click the project > Test   (Alt+F6)
  Requires JDK 17 or newer.

Command line (optional):  mvn test      and      mvn exec:java

Packages
  com.lhm.model    domain classes (Patient, Prescription, RepeatPrescription, TreatmentCourse ...)
  com.lhm.payment  Bridge pattern: Payment (abstraction) and PaymentProcessor (implementor)
  com.lhm.ocl      OCL rules: BusinessRule catalogue, Ocl helper (inv/pre/post), PrescriptionConstraints
  com.lhm.service  LHMSystem (system class / facade) and RepeatScheduler
  com.lhm.app      Main - console demonstration with test data
  src/test/java    JUnit 5 unit and integration tests
