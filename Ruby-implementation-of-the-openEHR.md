# Implementation overview
In this project, we are implementing the openEHR specifications by Ruby. The mission goal is to establish agile EHR development infrastructure using Ruby on Rails.

This project includes three major packages, RM, AM and Parser/Serializer.

## Nomenclature
The original class nomenclature uses only capital and underscore, because of Eiffel grammatical rule. We use camel case for class/module nomenclature, and _ connection on method nomenclature like Rails convention.

## RM(Reference model)
RM defines data types, data structures, supportive information models.
