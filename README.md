# BrightPath Institute: Student Enrollment, Batch Scheduling, Fee Collection and Fee Waiver Approval System

A Salesforce Platform capstone project built in a Developer Edition org.

## Problem Statement
BrightPath Institute runs coding, design and finance courses from centres in Karnataka, Maharashtra and Tamil Nadu. Enrolments are tracked in Excel, attendance on paper and fees by email and phone. Batches get overbooked, student records are lost or duplicated, fee waivers are approved verbally, and management cannot see overdue fees or low attendance.

## Solution
A Salesforce app that centralises students, courses, batches and fees, with automated controls and approvals.

## Features
- 7 custom objects: Student, Course, Batch, Enrollment (junction), Fee Payment, Attendance, Instructor
- Standard objects: Account and Contact
- Validation rules to stop batch overbooking
- Flows for fee tracking and overdue alerts
- Tiered fee waiver approval: Centre Manager up to 10%, Regional Manager up to 25%, Director above 25%
- Reports and an executive dashboard

## Data Model
3 master-detail relationships, 5 lookups. See `ERD.png`.

## Demo
Demo video coming soon


## Author
[Shaik nagur hanif]
