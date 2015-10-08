## EASOL - Educator and Student Open Learning

EASOL helps teachers and school leaders bring their favorite educational technologies together onto one platform so that they can optimize learning. Educators can choose to integrate various data sources and blended learning tools so that they "talk" to one another and, therefore, allow them to get the most out of these systems. It’s all about making the use of educational technology easier and more powerful. What will you create on your EASOL?

The EASOL development team includes teachers, school leaders, data specialists and software engineers. Each element of the system is piloted in real classrooms so that we can get on-the-ground, real world feedback to inform the kind and format of educational technologies included in EASOL.

## Documentation

### EASOL Dashboard

* [EASOL Dashboard Installation](https://github.com/EASOL/easol/wiki/EASOL:--Installation)
* [EASOL Data Ingestion](https://github.com/EASOL/easol/wiki/EASOL:--Data-Ingestion)

### API Playbook

* [Obtain token via OAuth](https://github.com/EASOL/easol/wiki/API-Playbook:-Obtain-token-via-OAuth)
* [List educational organizations (districts and schools)](https://github.com/EASOL/easol/wiki/API-Playbook:-List-educational-organizations-(districts-and-schools))
* [List staff and staff-sections](https://github.com/EASOL/easol/wiki/API-Playbook:-List-staff-and-staff-sections)

## Prerequisites

Presently EASOL has been developed to run on Windows environment. It can be ported to Linux environment, but no testing or verification has been completed at this point.  It is built on top of the Ed-Fi standards using Apache or Nginx, PHP 5.5, CodeIgniter, and MS SQL Server 2012.

* **Microsoft SQL Server 2012** - EASOL has been developed using Microsoft Azure as the backend.  Technology assets from the Ed-Fi Alliance (schema and API Server) are Windows based resulting in this platform selection.  Postgres support is on the backlog for implementation.  You can use your own local instance of an SQL server instance as well. Azure provides a stable, instant and scalable database for your evaluation, testing, and deployment requirements.
* **Apache 2 or Nginx 1.9**
* **PHP 5.5**

## Licensing

EASOL is licensed under GPL v3. This application is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program (see LICENSE.md).  If not, see <http://www.gnu.org/licenses/>.