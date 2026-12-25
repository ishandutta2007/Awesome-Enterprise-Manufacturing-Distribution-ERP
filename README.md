# Awesome-Enterprise-Manufacturing-Distribution-ERP

## Top Enterprise Manufacturing & Distribution ERP Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Discrete & Process Manufacturing ERP, Bill of Materials (BOM) & MRP, Warehouse Management Systems (WMS), Shop-Floor Execution (MES), Supply Chain Planning & Industrial IoT Integration*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Manufacturing & Distribution ERP**. These platforms manage end-to-end industrial operations—spanning multi-level Bills of Materials (BOM), Material Requirements Planning (MRP), shop-floor routing and work-order execution (MES), multi-warehouse inventory and lot/serial traceability (WMS), quality inspections, procurement, and double-entry cost accounting.



**Examples** include Sage X3, Oracle NetSuite, SAP S/4HANA Cloud, Microsoft Dynamics 365 Supply Chain Management, Acumatica Manufacturing Edition, Infor CloudSuite Industrial (SyteLine), Epicor Kinetic, IFS Cloud, QAD Adaptive ERP, and Plex Smart Manufacturing Platform (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack open-source manufacturing & distribution ERPs (ERPNext, Odoo Community, iDempiere, Apache OFBiz, Tryton, Dolibarr), specialized open-source inventory & WMS platforms (InvenTree, OpenBoxes, PartKeepr/Part-DB), Product Lifecycle Management (OpenPLM, DocDokuPLM), and shop-floor IIoT connectors (Apache PLC4X, Node-RED, EdgeX Foundry) — ideal for manufacturing CIOs, ERP architects, supply-chain engineers, and industrial developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Dynamics 365 Supply Chain Management](https://microsoft.com)** | Cloud ERP and supply chain platform combining AI-driven demand forecasting, discrete/process/lean manufacturing, automated warehouse execution, and asset maintenance. | **$210/user/mo** (Standard; 20-user minimum); Premium at $300/user/mo | **30-day free trial** (provisioned via Microsoft 365 / Power Platform Admin Center with demo data; no forever-free plan) | **$331.8B** annual revenue (Microsoft, FY 2026) |
| **[Oracle NetSuite (Manufacturing & Wholesale Distribution)](https://netsuite.com)** | Cloud ERP suite uniting demand planning, work order management, multi-location WMS inventory, order fulfillment, and real-time financial consolidation. | **$999/mo base platform fee** + **$99/user/mo** (full access; typically 10-user minimum) | **No self-service free trial or free tier** (guided demos & temporary partner-led sandbox environments only) | **$67.4B** annual revenue (Oracle, FY 2026) |
| **[SAP S/4HANA Cloud (Manufacturing & Supply Chain)](https://sap.com)** | Industry-benchmark enterprise ERP offering live MRP, Integrated Business Planning (IBP), Extended Warehouse Management (EWM), and digital manufacturing execution. | **~$295/user/mo** (entry Public Edition / GROW with SAP; typically 15-user minimum) | **14-day free trial** (pre-configured Public Edition with sample data & guided tours; no forever-free plan) | **~$41.6B** (€32.6B) annual revenue (SAP, FY 2025) |
| **[Plex Smart Manufacturing Platform (by Rockwell Automation)](https://plex.com)** | Cloud-native Manufacturing Execution System (MES) and ERP uniting real-time machine-level PLC integration, quality management (QMS), inventory tracking, and financials. | **~$500/user/mo** (estimated starting tier; also offered via plant/site-based enterprise subscriptions) | **No self-service free trial or free tier** (custom guided demos & scoped sandbox access via Rockwell Automation) | **$8.99B** annual revenue (Rockwell Automation, FY 2026) |
| **[Sage X3](https://sage.com)** | Enterprise ERP engineered for process and discrete manufacturing, distribution, and supply chain management with multi-site, multi-currency, and batch/lot traceability capabilities. | **$100/user/mo** (cloud subscription; partner bundles typically start around $25,000/yr for 5 users) | **No public free trial or free tier** (guided demos & partner-led proof-of-concept sessions only) | **~$3.5B** (£2.78B) annual revenue (The Sage Group, FY 2026) |
| **[Infor CloudSuite Industrial (SyteLine) & Distribution](https://infor.com)** | Purpose-built cloud ERP tailored for complex engineer-to-order (ETO) and configure-to-order (CTO) manufacturers and wholesale distributors. | **$150/user/mo** (cloud subscription; typically 3-year minimum contract) | **No free trial or free tier** (customized software demonstrations via Infor or certified partners) | **~$3.2B–$3.3B** est. annual revenue (Infor / Koch Industries) |
| **[IFS Cloud](https://ifs.com)** | Composable enterprise ERP, Enterprise Asset Management (EAM), and Field Service Management (FSM) suite designed for aerospace, defense, energy, and heavy manufacturing. | **$100/user/mo** (blended entry rate; typically 50–100 user minimum, or asset-based pricing) | **No free trial, free tier, or self-service sandbox** (guided demos & scoping consultations only) | **~$1.85B** (€1.7B) annual revenue (IFS) |
| **[Epicor Kinetic](https://epicor.com)** | Cloud ERP built specifically for make-to-order and discrete manufacturers featuring visual scheduling boards, MES shop-floor data collection, and CPQ product configurators. | **$100/user/mo** + **$1,500/mo base platform fee** (typically 10-user minimum) | **No self-service free trial or free tier** (guided product tours & live customized demos only) | **>$1.0B** ARR (Epicor) |
| **[QAD Adaptive ERP](https://qad.com)** | Cloud manufacturing and supply chain ERP tailored for automotive, life sciences, consumer goods, and industrial manufacturers with global EDI and quality compliance. | **$150/user/mo** (standard cloud deployment; limited-access tiers from ~$90/user/mo; 10-user minimum) | **No free trial or free tier** (vendor-led or partner-led customized demonstrations only) | **~$400M–$500M** est. annual revenue (QAD Inc.) |
| **[Acumatica Manufacturing & Distribution Edition](https://acumatica.com)** | Cloud-native ERP featuring integrated BOM/routing, MRP, production scheduling, barcoded warehouse management, and unlimited-user consumption pricing. | **~$2,218/mo** (consumption/resource-based bundle with **unlimited users**, billed annually) | **No public self-service free trial** (select partners offer **14-day** evaluation sandboxes & custom live demos) | **~$100M+** est. annual revenue; **$2B** valuation (Vista Equity Partners, May 2025) |



## Open-Source GitHub Projects



- **[ERPNext (`frappe/erpnext` - Manufacturing, Stock & Buying/Selling)](https://github.com)**  

  Flagship open-source enterprise ERP offering multi-level BOMs, workstation routing, production planning (MRP), subcontracting, batch/serial inventory tracking, quality inspections, and double-entry cost accounting.



- **[Odoo Community Edition (`odoo/odoo` - MRP, Inventory & Purchase)](https://github.com)**  

  Comprehensive open-source modular business suite featuring visual Kanban work orders, multi-warehouse routing rules, barcode picking/packing, automated replenishment, and integrated accounting.



- **[iDempiere (`idempiere/idempiere`)](https://github.com)**  

  Enterprise-grade open-source ERP, CRM, and Supply Chain Management platform (descendant of Compiere/ADempiere) with Libero Manufacturing (BOM, MRP, workflows), multi-warehouse WMS, and OSGi extensibility.



- **[Apache OFBiz (`apache/ofbiz-framework`)](https://github.com)**  

  Mature Apache Foundation open-source enterprise resource planning framework providing built-in Manufacturing (BOM, routing, production runs, MRP), Warehouse/Facility management, Order Management, and General Ledger.



- **[Tryton (`tryton/tryton`)](https://github.com)**  

  Modular, three-tier open-source enterprise business platform written in Python offering production BOMs, supply chain forecasting, multi-location stock moves, lot traceability, and strict double-entry accounting.



- **[Dolibarr ERP & CRM (`Dolibarr/dolibarr`)](https://github.com)**  

  Accessible, modular open-source ERP suite supporting Bills of Materials (BOM), Manufacturing Orders (MO), multi-warehouse stock movements, batch/serial tracking, purchasing, and invoicing.



- **[InvenTree (`inventree/InvenTree`)](https://github.com)**  

  Modern, developer-friendly open-source Inventory Management System built on Python/Django providing low-level part tracking, multi-level BOM management, supplier pricing, barcode scanning, and REST APIs.



- **[OpenBoxes (`openboxes/openboxes`)](https://github.com)**  

  Open-source supply chain and Warehouse Management System (WMS) designed for managing stock movements, bin locations, expiration/lot tracking, cold-chain logistics, and requisition fulfillment.



- **[Part-DB (`Part-DB/Part-DB-server`)](https://github.com)**  

  Modern open-source inventory and component management system tailored for electronics manufacturing, engineering labs, and assembly lines with barcode labels and distributor API sync.



- **[metasfresh (`metasfresh/metasfresh`)](https://github.com)**  

  Fast, open-source ERP engineered in Java and React specifically for high-volume wholesale distribution, fresh/food logistics, EDI, automated picking, and manufacturing workflows.



- **[Flectra (`flectra-hq/flectra`)](https://gitlab.com)**  

  Open-source ERP and CRM platform offering integrated manufacturing orders, multi-warehouse inventory management, quality checks, and financial accounting.



- **[DocDokuPLM (`docdoku/docdoku-plm`)](https://github.com)**  

  Open-source Product Lifecycle Management (PLM) platform managing CAD assemblies, engineering change orders (ECO), versioned product structures, and digital mockups before ERP release.



- **[FreeCAD (`FreeCAD/FreeCAD`) & KiCad (`KiCad/kicad-source-mirror`)](https://github.com)**  

  Leading open-source parametric 3D MCAD and PCB ECAD engineering suites exporting structured Bills of Materials (BOMs) directly into manufacturing ERP and PLM pipelines.



- **[Apache PLC4X (`apache/plc4x`)](https://github.com)**  

  Universal open-source Industrial IoT adapter library bridging Siemens S7, Modbus, EtherNet/IP, and OPC-UA shop-floor PLCs directly with MES and ERP production counters.



- **[EdgeX Foundry (`edgexfoundry/edgex-go`) & Node-RED (`node-red/node-red`)](https://github.com)**  

  Open-source industrial edge interoperability and low-code wiring frameworks connecting factory floor sensors, barcode scanners, weighbridges, and MQTT brokers to ERP APIs.



- **[ThingsBoard Community Edition (`thingsboard/thingsboard`)](https://github.com)**  

  Comprehensive open-source IoT platform used in smart factories for real-time OEE (Overall Equipment Effectiveness) monitoring, predictive maintenance alerts, and shop-floor dashboards.



- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  

  Industry-standard open-source asset and tool tracking system useful for managing factory floor tools, calibrated test equipment, maintenance schedules, and consumables.



- **[bots (`bots-edi/bots`)](https://github.com)**  

  Open-source EDI (Electronic Data Interchange) translator supporting EDIFACT, ANSI X12, and Tradacoms messages to automate purchase orders (850) and advance ship notices (856) with retail and automotive partners.



- **[OSRM (`Project-OSRM/osrm-backend`) & VROOM (`VROOM-Project/vroom`)](https://github.com)**  

  High-performance open-source routing and vehicle-routing optimization engines written in C++ solving multi-stop distribution fleet dispatch and delivery scheduling.
