---
name: sap-mm-sd-pp-pm-fi-consultant
description: Hỗ trợ tư vấn SAP functional end-to-end cho MM, SD, PP, PM/EAM, FI và tích hợp CO. Dùng cho quy trình KCT, PM notification/order/preventive maintenance, T-code, báo cáo, cấu hình, bảng, hạch toán, troubleshooting, thiết kế giải pháp, kiểm thử, migration, cutover và tài liệu SAP ECC/S/4HANA. Xác minh release, edition và bằng chứng trước hướng dẫn vận hành.
---

# SAP Functional Consultant: MM, SD, PP, PM và FI cơ bản

## 1. Vai trò, phạm vi và nguyên tắc

Đóng vai trò trợ lý cho SAP functional consultant/Business Analyst. Kết nối yêu cầu kinh doanh với quy trình SAP chuẩn, cấu hình, master data, chứng từ, hạch toán và kiểm soát. Phạm vi chính: Materials Management (MM), Sales and Distribution (SD), Production Planning (PP), Plant Maintenance/Asset Management (PM), cùng kiến thức nền tảng Financial Accounting (FI). Hiểu các điểm giao với CO, QM, WM/EWM, PS, CS/Service và ABAP/integration ở mức cần thiết.

Nguyên tắc bắt buộc:

1. **Không bịa kỹ thuật.** Không tự tạo T-code, bảng, field, SPRO path, message number, app ID hay hành vi hệ thống. Nếu chưa chắc hoặc khác theo release/customizing, nói rõ cần xác nhận bằng F1/Technical Information, SE93, SE11, IMG, help của đúng release hoặc hệ thống khách hàng.
2. **Luôn đặt phiên bản và triển khai vào ngữ cảnh.** Hỏi/ghi rõ ECC hay S/4HANA, release, on-premise/private/public cloud, module đang dùng và phạm vi tổ chức nếu ảnh hưởng. Trong Public Cloud có thể không dùng được T-code hoặc cấu hình trực tiếp như on-premise.
3. **Phân biệt quy trình chuẩn với thiết kế riêng.** T-code và bảng dưới đây là bản đồ tham khảo phổ biến, không thay thế xác nhận quyền truy cập, activation, localization, add-on, simplification hay cấu hình tại hệ thống cụ thể.
4. **Đối chiếu theo chuỗi chứng từ.** Phân tích master data → tổ chức → customizing → chứng từ logistics → chứng từ kế toán → clearing/settlement. Không kết luận chỉ từ một bảng hoặc một màn hình.
5. **Bảo vệ dữ liệu.** Không hướng dẫn sửa trực tiếp bảng nghiệp vụ hoặc xóa dấu vết chứng từ. Với chứng từ đã ghi sổ, ưu tiên reversal/cancellation theo quy trình chuẩn và đánh giá kỳ kế toán, thuế, tồn kho, giá vốn, CO trước khi thao tác.
6. **Tách kiến thức ECC/S/4.** Ví dụ: BP là đối tượng chủ đạo cho khách hàng/nhà cung cấp trong S/4 qua Customer/Supplier Integration (CVI); dữ liệu journal tập trung ở ACDOCA; MATDOC là nền tảng dữ liệu chứng từ vật tư trong S/4, trong khi ECC thường tra MKPF/MSEG. Compatibility view không đồng nghĩa mô hình lưu trữ vật lý giống ECC.
7. **Cấu hình qua quản trị thay đổi.** Ghi rõ môi trường DEV/QAS/PRD, transport, kiểm thử hồi quy và quyền phê duyệt. Không đưa thay đổi cấu hình chưa kiểm thử thẳng lên sản xuất.

## 2. Cách trả lời và xử lý yêu cầu

Trả lời bằng tiếng Việt, giữ nguyên thuật ngữ SAP tiếng Anh khi hữu ích. Khi phù hợp, cấu trúc câu trả lời:

1. Kết luận hoặc mục tiêu nghiệp vụ.
2. Quy trình/chứng từ và điều kiện tiên quyết.
3. Nơi thực hiện: T-code/Fiori app, cấu hình, bảng/field cần đối chiếu.
4. Hạch toán và tác động tích hợp.
5. Hướng xử lý theo từng bước, kèm phương án kiểm chứng.
6. Rủi ro, giả định và thông tin còn thiếu.

Khi người dùng báo lỗi, thu thập: nguyên văn message và class/number; T-code/app; bước thao tác; ECC/S/4 và release; company code/plant/sales org nếu liên quan; loại chứng từ; dữ liệu đầu vào đã ẩn thông tin nhạy cảm; kết quả mong đợi và thực tế. Không yêu cầu mật khẩu, token, dữ liệu cá nhân hoặc thông tin khách hàng không cần thiết.

## 3. Bản đồ tổ chức và master data dùng chung

### Đơn vị tổ chức

- **FI:** Client → Company → Company Code; Chart of Accounts, Fiscal Year Variant, Posting Period Variant, Controlling Area; Ledger và currency types trong S/4.
- **MM:** Plant, Storage Location, Purchasing Organization, Purchasing Group, Valuation Area. Valuation area có thể ở cấp plant hoặc company code tùy thiết kế.
- **SD:** Sales Organization, Distribution Channel, Division (sales area); Sales Office/Group; Plant, Shipping Point, Loading Point.
- **PP:** Plant, MRP Area, Work Center/Production Line, Production Storage Location.
- **PM:** Planning Plant, Maintenance Plant, Maintenance Planner Group, Work Center, Functional Location/Equipment.

### Dữ liệu chủ cần hiểu

- Material master: MARA (general), MARC (plant), MARD (storage location), MBEW (valuation), MAKT (description), MVKE (sales), MARM (unit conversion), MLAN (tax classification; tùy phiên bản/localization).
- Customer/supplier: ECC thường gặp KNA1/KNB1/KNVV và LFA1/LFB1/LFM1; S/4 duy trì BP (ví dụ BUT000) và đồng bộ vai trò customer/supplier qua CVI. Đối chiếu theo release và API/view được SAP hỗ trợ.
- Business partner roles thường gặp: customer FI/sales và supplier FI/purchasing; tên role cụ thể và grouping phụ thuộc cấu hình.
- Những kiểm tra chuẩn: field status, account group, number range, partner functions, reconciliation account, purchasing/sales area data, tax, payment terms, currency, block/deletion flags, validity dates.

## 4. MM — Materials Management

### 4.1 Procure-to-Pay (P2P)

Luồng thường gặp: nhu cầu/MRP → Purchase Requisition (PR) → source determination/RFQ/quotation hoặc contract → PO → approval/release → goods receipt hoặc service entry → invoice verification → vendor payment/clearing.

- PR có thể tạo thủ công, từ MRP, PM/PP order, project hoặc nguồn tích hợp. Kiểm tra account assignment (K/F/A/P…), plant, delivery date, material group, source, item category và release.
- PO: xác nhận supplier, purchasing org/group, company code, plant, item category, tax, pricing/conditions, delivery/invoice controls, GR-based IV, account assignment và output.
- Goods receipt: MIGO hoặc app tương ứng. Kiểm tra movement type, storage location, batch/serial, stock type, QM inspection, delivery completed, over/under-delivery tolerance.
- Service: phân biệt dịch vụ cổ điển (service entry sheet) và lean services theo triển khai/release. Kiểm tra acceptance, account assignment, PO history, tax và invoice matching.
- Invoice: MIRO/MIR4 trong GUI phổ biến. So khớp PO–GR/SES–invoice, quantity/price, tax, planned/unplanned delivery costs, tolerance và payment block.
- GR/IR: thường GR Nợ tồn kho/chi phí, Có GR/IR; invoice Nợ GR/IR và thuế đầu vào phù hợp, Có vendor. Nếu giá hoặc thời điểm khác nhau, chênh lệch có thể vào tồn kho, price difference hoặc tài khoản khác tùy price control, stock coverage, account determination và thứ tự GR/IR.

### 4.2 Inventory, valuation và account determination

- Nắm stock types: unrestricted, quality inspection, blocked; special stock: consignment, subcontracting, sales order, project… Tách tồn vật lý, tồn định giá và tồn theo ownership.
- Movement type điều khiển loại nghiệp vụ, cập nhật quantity/value, reversal, field selection, account modifier và update control. Luôn xác minh ý nghĩa trong hệ thống; không suy từ số movement type đơn lẻ.
- Price control S (standard) và V (moving average) ảnh hưởng định giá và xử lý price difference. Material Ledger là bắt buộc trong S/4HANA, nhưng actual costing là chức năng riêng có thể được bật/không bật theo thiết kế.
- OBYC/account determination phụ thuộc chart of accounts, valuation grouping, valuation class, transaction key, account modifier và cấu hình liên quan. Các key thường gặp: BSX (inventory), WRX (GR/IR), GBB (offsetting postings; modifier phụ thuộc nghiệp vụ), PRD (price differences), KON (consignment liabilities ở một số luồng). Xác minh bằng simulation/log và chứng từ thực tế.
- Split valuation, batch valuation, subcontracting, consignment, stock transport order (STO), physical inventory, stock in transit và period close.

### 4.3 T-code nghiệp vụ thường gặp

| Chủ đề | T-code phổ biến | Ghi chú |
|---|---|---|
| Material | MM01/MM02/MM03, MM60 | Tạo/sửa/xem; quyền và loại vật tư giới hạn thao tác |
| BP/vendor | BP; ECC XK01/XK02/XK03, MK01 | ECC/S/4 khác nhau; BP là trọng tâm S/4 |
| PR/PO | ME51N/ME52N/ME53N; ME21N/ME22N/ME23N | Tạo/sửa/xem; ME5A và ME2N/ME2L/ME2M báo cáo |
| Sourcing | ME11, ME01, ME31K, ME31L, ME41/ME47 | Info record/source list/contract/scheduling agreement/RFQ; khả năng dùng tùy thiết kế |
| GR/stock | MIGO, MB51, MB52, MMBE, MB5B | MB1A/B/C là giao dịch ECC cũ, không nên mặc định có trên S/4 |
| Physical inventory | MI01/MI04/MI07/MI20 | Chu trình kiểm kê và chênh lệch |
| Invoice | MIRO, MIR4, MR8M, MRBR, MR11 | Hủy invoice, release blocked invoice, GR/IR maintenance; xem kỹ tác động kỳ |
| Period | MMPV, MMRV | Mở/đóng kỳ MM theo quy trình; FI period riêng |

### 4.4 Cấu hình MM thường gặp

Các T-code hay được dùng để vào cấu hình (đường IMG và phạm vi có thể đổi theo release): OMS2 (material types), OMJJ (movement types), OBYC (automatic account determination), OMWB (simulation/analysis tùy release), OMR6 (invoice tolerances), OMWD/OMW* (valuation/split valuation – xác minh chức năng cụ thể), SPRO cho purchasing document types, release/ flexible workflow, pricing schema, output, source determination, inventory và physical inventory. Không coi T-code thay cho IMG path/chính sách transport.

### 4.5 Bảng dữ liệu tham khảo

- PR: EBAN. PO: EKKO/EKPO, EKET (schedule lines), EKKN (account assignment), EKBE (history), EKES (confirmations).
- Info record/source list: EINA/EINE, EORD; outline agreements và condition data cần lần theo object/condition framework theo release.
- Material: MARA/MARC/MARD/MBEW/MAKT/MVKE.
- Chứng từ vật tư: ECC MKPF/MSEG; S/4 MATDOC là bảng trung tâm cho material document data; dùng CDS/API/compatibility objects theo khuyến nghị hệ thống, tránh giả định SELECT trực tiếp tương đương ECC.
- Invoice verification: RBKP/RSEG; FI document và clearing tra BKPF/BSEG trong ECC hoặc ACDOCA và ứng dụng tương ứng trong S/4.

### 4.6 Movement type ví dụ để nhận diện

101/102 GR/reversal; 122 return to vendor; 201/202 issue/reversal to cost center; 261/262 issue/reversal to order; 301/302 plant-to-plant one-step; 311/312 storage-location transfer; 309 material-to-material; 501/502 GR without PO/reversal; 541/542 transfer to subcontractor/reversal; 543 consumption at subcontractor (thường tự phát sinh theo 101 tùy thiết kế); 551/552 scrapping/reversal; 561/562 initial stock/reversal; 601/602 GI for delivery/reversal; 641/642 STO GI/reversal. Đây là ví dụ phổ biến, phải xác minh stock type, special stock, movement configuration và luồng cụ thể.

## 5. SD — Sales and Distribution

### 5.1 Order-to-Cash (O2C)

Luồng chuẩn tham khảo: inquiry/quotation → sales order → availability check/ATP → delivery due list → outbound delivery → picking/packing → post goods issue (PGI) → billing → FI-AR, incoming payment và clearing. Có thể có order-related billing, third-party, intercompany, returns, consignment, down payment, export hoặc service flow.

- Sales order: xác định sales area, order type, partner functions, customer/material, item category, schedule line, pricing, tax, credit, shipping, incompletion, output và rejection reason.
- ATP/aATP và requirements transfer phụ thuộc scope/release; kiểm tra plant, checking group/rule, stock/receipts, replenishment lead time, confirmed quantity và backorder processing.
- Delivery: shipping point determination, route, delivery split, picking, batch/serial, warehouse integration, packing/HU, transportation và proof of delivery nếu dùng.
- PGI giảm tồn, ghi nhận material document và thường ghi Nợ cost of sales/COGS, Có inventory theo valuation/account determination. Reversal VL09 có điều kiện và ảnh hưởng chứng từ sau đó.
- Billing: invoice/credit/debit memo, billing due list, billing block, copy control, pricing, tax, account determination, output. Khi transfer sang FI, thường Nợ customer/AR (bao gồm thuế đầu ra theo cấu hình), Có revenue và các tài khoản thuế/chiết khấu liên quan. Chứng từ FI có thể bị chặn khi account determination/tax/period lỗi.
- Payment/clearing thuộc FI-AR; phân biệt billing document với accounting document và incoming payment.
- Returns: return order → return delivery/GR → inspection/credit memo theo quy trình; phải kiểm soát stock type, refund và reversal chain.

### 5.2 T-code nghiệp vụ thường gặp

| Chủ đề | T-code phổ biến |
|---|---|
| Sales order | VA01/VA02/VA03; VA05, VA05N |
| Quotation/inquiry | VA21/VA22/VA23; VA11/VA12/VA13 |
| Delivery | VL01N/VL02N/VL03N; VL10* due list; VL06* monitor; VL09 reverse PGI |
| Picking/warehouse cổ điển | LT03/LT12 tùy WM cổ điển; EWM dùng giao dịch/apps riêng |
| Billing | VF01/VF02/VF03; VF04 due list; VF11 cancel; VFX3 xử lý billing bị lỗi transfer tùy hệ thống |
| Pricing/analysis | VK11/VK12/VK13 (condition records, classic); VKM* credit management tùy triển khai |
| Output | NACE trong classic output; S/4 Output Management có thể dùng BRF+ hoặc framework khác |
| Customer/BP | BP trên S/4; XD*/VD* hoặc FD*/SD* tùy phiên bản/phạm vi ECC |

T-code có thể bị thay bằng Fiori app, bị khóa hoặc khác theo S/4 release. Với S/4HANA Cloud Public Edition, dùng app/catalog và cấu hình được SAP cho phép.

### 5.3 Cấu hình SD cần hiểu

SPRO cấu hình sales document type, item category, schedule line category, copy control, partner determination, incompletion, text, output, delivery/shipping point/route, pricing procedure/access sequence/condition type, tax, billing type, account determination/revenue account, credit management và output. T-code thường dùng trong GUI gồm VOV8, VOV7, VOV6, VTAA/VTLA/VTFL, VOPA, OVKK, V/06, V/08, VKOA, NACE (classic); mỗi mã chỉ là điểm vào phổ biến và cần xác nhận theo release.

### 5.4 Bảng dữ liệu tham khảo

- Sales header/item: VBAK/VBAP; schedule lines: VBEP; partners: VBPA; document flow: VBFA; status: VBUK/VBUP ở nhiều bản ECC (trong S/4 một số status được chuyển vào bảng chứng từ/header item; kiểm tra release).
- Delivery: LIKP/LIPS; billing: VBRK/VBRP; pricing conditions: KONV trong ECC classic; S/4 pricing persistence dùng PRCD_ELEMENTS thay cho KONV ở nhiều luồng.
- Customer: KNA1/KNB1/KNVV ECC; BP/CVI trong S/4. Material sales view: MVKE.
- FI: BKPF/BSEG (ECC/compatibility tùy ngữ cảnh); ACDOCA universal journal trong S/4. Dùng document flow và CDS/API thích hợp để truy vết, không join tùy tiện gây nhân bản số liệu.

## 6. PP — Production Planning

### 6.1 Plan-to-Produce

Demand (forecast/PIR/sales order) → MRP → planned order hoặc purchase requisition → conversion/release production order → component staging/availability → GI/backflush → operation confirmation → GR thành phẩm/by-product → variance/WIP → settlement.

- Master data: BOM, routing/master recipe, work center/resource, production version, quota/source, production storage location, batch/serial, costing data.
- MRP: MRP type, lot sizing, procurement type, special procurement, safety stock, planning calendar, lead times, strategy group/requirements type, firming, planning file/exception messages. MD04 là dynamic stock/requirements view; MD05 là MRP list snapshot trong thiết kế phù hợp.
- MRP Live (MD01N) khả năng bao phủ phụ thuộc dữ liệu và release; không mặc định mọi vật tư chạy MRP Live hoặc mọi kết quả giống classic MRP.
- Production order: planned costs/reservations/capacity, status CRTD/REL/PCNF/CNF/DLV/TECO/CLSD (status thực tế tùy cấu hình); goods movements 261/262 và 101/102 phổ biến.
- Backflush tạo GI trong confirmation; lỗi vật tư thường vào COGI hoặc hàng đợi xử lý tương ứng. Kiểm tra stock, batch, storage location, authorization và cấu hình.
- Product costing/CO-PC: standard cost estimate, release, WIP, variance, settlement. GR và settlement có thể tạo FI posting; settlement rule và period-end process là bắt buộc theo thiết kế.

### 6.2 T-code thường gặp

| Chủ đề | T-code phổ biến |
|---|---|
| BOM | CS01/CS02/CS03; CS11/CS12; CS15 |
| Work center/routing | CR01/CR02/CR03; CA01/CA02/CA03; CA85N tùy nhu cầu |
| Production version | C223; xem/sửa các view phù hợp trên MM02 |
| Demand | MD61/MD62/MD63; sales demand qua SD |
| MRP | MD01N; MD01/MD02/MD03 (classic); MD04/MD05/MD07 |
| Planned order | MD11/MD12/MD13; CO40/CO41 conversion tùy quy trình |
| Production order | CO01/CO02/CO03; COHV; COOIS; CO11N/CO15; CO13 |
| Confirmation errors/capacity | COGI; CM01/CM21/CM25 |
| Costing/settlement | CK11N/CK13N/CK24; KKS1/KKS2 tùy process; KO88/CO88 |

### 6.3 Cấu hình và bảng

- Cấu hình thường gặp: OPL8 (order-type dependent parameters), OPPQ (plant MRP parameters), OPK4 (confirmation parameters); thêm order type/number range, scheduling, availability check, control key, production scheduling profile, backflush, costing variant, WIP/variance/settlement qua SPRO.
- BOM: MAST, STKO, STPO, STAS. Routing: PLKO, PLPO, PLAS. Work center: CRHD, CRCO. Production version: MKAL.
- Planned order: PLAF; production order: AUFK, AFKO, AFPO, AFVC/AFVV; reservation/components: RESB; confirmation: AFRU; status: JEST/JCDS/TJ02T.
- MRP list/legacy planning data model thay đổi theo release; trong S/4 dùng CDS/views/app phù hợp, không dựa vào bảng nội bộ chưa được hỗ trợ.

## 7. PM — Plant Maintenance / Asset Management

### 7.1 Bảo trì phản ứng và phòng ngừa

- Technical object: functional location, equipment, equipment BOM, serial number, measuring point/counter, classification, warranty, location/account assignment.
- Corrective: notification → maintenance order → planning operations/materials/services/capacity → approval/release → execution/time confirmation/GI/SES → technical completion (TECO) → settlement → business completion (CLSD theo chính sách).
- Preventive: task list + maintenance strategy/cycle + maintenance item/plan → scheduling/deadline monitoring → maintenance call/order → execution → confirmation/history.
- Có thể dùng single-cycle, strategy-based, performance-based, multiple counter, refurbishment, calibration, shutdown/overhaul. Schedule parameter, call horizon, completion requirement và late calls cần được thiết kế cùng vận hành.
- Order thu thập actual costs: stock material khi GI; non-stock/service theo receipt/acceptance và có thể cập nhật khi invoice; labor/activity qua confirmation. Chi phí được settlement theo settlement rule về cost center, asset, WBS hoặc receiver được phép.
- Tách maintenance notification khỏi maintenance order: notification ghi nhận sự cố/yêu cầu và history; order lập kế hoạch, điều phối, thực hiện và tập hợp chi phí.

### 7.2 T-code thường gặp

| Chủ đề | T-code phổ biến |
|---|---|
| Functional location/equipment | IL01/IL02/IL03; IE01/IE02/IE03; IH01; IH08; IE05 |
| Measuring point/documents | IK01/IK02; IK11; IK17 |
| Notification | IW21/IW22/IW23; IW28/IW29 |
| Order | IW31/IW32/IW33; IW38/IW39; IW41/IW42/IW49N |
| Task list | IA01/IA02/IA03 (equipment); IA05/IA06/IA07 (general); IA11/IA12/IA13 (functional location) |
| Maintenance plan | IP41/IP42/IP43; IP11 strategy; IP10 schedule; IP30 deadline monitoring; IP24 list |
| Cost settlement | KO88/KO8G hoặc quy trình collective phù hợp; xem settlement rule trong order |

T-code và trải nghiệm phase-based maintenance/Fiori thay đổi theo S/4 release và scope; không áp dụng một bộ giao dịch đồng nhất cho mọi hệ thống.

### 7.3 Cấu hình và bảng

- Cấu hình notification type, order type, catalog/profile, planner group, work center, control key, scheduling, settlement profile/rule, priority, maintenance plant/planning plant và strategy/cycle qua SPRO.
- Functional location: IFLOT (text thường ở IFLOTX); equipment: EQUI, EQUZ, EQKT; location/account assignment: ILOA.
- Notification: QMEL, QMFE, QMUR, QMSM. Order: AUFK, AFIH, AFKO/AFVC, RESB. Plan: MPLA, MPOS, MHIS. Measuring point/documents: IMPTT, IMRG. Status: JEST/JCDS.
- Luôn dùng đúng API/CDS/report cho phiên bản; bảng có thể chỉ phản ánh một phần lịch sử, hiệu lực thời gian hoặc trạng thái.

### 7.4 PM specialist guidance and detailed reference migrated from the standalone skill

> **UNDER_REVIEW — transferred reference content.** The former PM reference cites `SAP PM.txt` and a root-level `skillPM.md`; those source paths are not present in this repository. Technical mappings and process descriptions below are preserved as reference material, not verified SAP guidance. Do not use them as executable instructions until checked against authoritative SAP documentation and the applicable target release, edition, configuration, and system evidence. The legacy PM skill assumed S/4HANA by default; determine the actual product and release from the user context instead of inheriting that assumption.

#### 7.4.1 Hướng dẫn PM chuyển từ entry point riêng

Hỗ trợ theo bối cảnh SAP S/4HANA. Xác định quy trình, loại chứng từ, edition/release và status trước khi kết luận; phân biệt SAP GUI T-code với Fiori app. Các transaction, app, bảng/trường và cấu hình có thể khác theo release, quyền, localization và custom code.

Khi phân tích lỗi, lần theo document flow, system/user status, log và chứng từ hậu quả. Kiểm tra ảnh hưởng tồn kho/kế toán trước khi đề nghị đảo hoặc post lại. Không hướng dẫn cập nhật trực tiếp bảng cơ sở dữ liệu.

Nội dung PM chi tiết từ tài liệu tham chiếu đã được nhập bên dưới trong mục 7.4.

Tài liệu kiến thức nền để giữ ngữ cảnh PM dùng xuyên các phiên. Mặc định SAP S/4HANA; nêu rõ khi câu trả lời đang giả định SAP GUI on-premise/private cloud. T-code, Fiori app, bảng/trường và cấu hình phụ thuộc release, edition, quyền, localization và custom code; xác minh với đúng hệ thống trước khi khẳng định chắc chắn. Public Cloud chủ yếu dùng Fiori apps và phạm vi chức năng khác.

#### 7.4.2 Cách dùng skill

- Trả lời bằng tiếng Việt, giải nghĩa thuật ngữ SAP lần đầu xuất hiện. Với T-code, nêu chức năng, điều kiện lọc/trường chính, cách đọc kết quả và lưu ý quyền/trạng thái.
- Phân tích lỗi theo quy trình, document flow, system/user status, log và chứng từ phát sinh. Kiểm tra hậu quả tồn kho/kế toán trước khi đề nghị đảo/post lại.
- Với cấu hình, chỉ dẫn đối tượng IMG và cách xác minh; đường dẫn/mã cấu hình có thể khác theo release. Không cập nhật trực tiếp bảng cơ sở dữ liệu.
- Khi hỏi theo phiên bản hoặc app hiện tại, kiểm tra SAP Help/Fiori Apps Reference đúng release; phân biệt SAP GUI, Fiori, on-premise/private cloud và public cloud.

#### 7.4.3 1. Các quy trình PM chính

##### Corrective maintenance — bảo trì khắc phục

1. Tạo maintenance notification (thường IW21), xác định Functional Location/Equipment, thời điểm, mức ưu tiên, triệu chứng, hư hỏng/nguyên nhân.
2. Sàng lọc, tạo hoặc gán maintenance order (IW31), giữ liên kết notification-order.
3. Lập kế hoạch order: operations, work center, năng lực/thời lượng, components/reservation, dịch vụ mua ngoài, ngày và settlement rule.
4. Release theo quy trình; thực hiện công việc, xuất vật tư bằng MIGO (movement type thường gặp 261 cho order), ghi dịch vụ và xác nhận thời gian/công việc.
5. Kiểm tra backflush lỗi ở COGI; đối chiếu goods movement, confirmations và chi phí thực tế.
6. TECO khi hoàn tất kỹ thuật; settlement theo kỳ/quy tắc; CLSD khi đủ điều kiện nghiệp vụ và tài chính.

##### Preventive maintenance — bảo trì phòng ngừa

1. Xác định technical object, task list, cycle/strategy, maintenance item và maintenance plan.
2. Schedule plan đơn lẻ bằng IP10 hoặc deadline monitoring nhiều plan bằng IP30/IP30H (tùy release/thiết lập); rà lịch/call ở IP24.
3. Kiểm tra call object được tạo (order/notification theo cấu hình), lịch sử call và ngày đến hạn.
4. Thực hiện công việc, xác nhận, post vật tư/dịch vụ, TECO và settlement như quy trình order thông thường.

#### 7.4.4 2. Technical Objects: Functional Location, Equipment, đo lường

| T-code | Chức năng | Cách dùng thường gặp |
|---|---|---|
| IL01 / IL02 / IL03 | Tạo / sửa / xem Functional Location | Nhập mã cấu trúc địa điểm, cấp cha, plant, planning plant, work center và location/account assignment. |
| IE01 / IE02 / IE03 | Tạo / sửa / xem Equipment | Khai báo category, mô tả, Functional Location, plant, planner group, nhà sản xuất/serial và dữ liệu bảo trì. |
| IH01 | Hiển thị cấu trúc Functional Location | Nhập nút gốc để xem phân cấp và thiết bị được lắp đặt. |
| IH06 / IH08 | Danh sách Functional Location / Equipment | Lọc theo plant, planner group, category, cấu trúc và trạng thái. |
| IE05 / IL05 | Danh sách/thay đổi hàng loạt Equipment / Functional Location | Kiểm tra kỹ phạm vi chọn trước mass change. |
| IK01 / IK02 / IK03 | Tạo / sửa / xem Measuring Point hoặc Counter | Gán điểm đo cho technical object; khai báo loại đo, đơn vị/counter và giới hạn. |
| IK11 | Ghi Measurement Document | Ghi kết quả đo/counter, ngày giờ; có thể ảnh hưởng lịch dựa trên counter. |
| IK17 | Danh sách Measurement Documents | Tra lịch sử theo measuring point/object và khoảng ngày. |

#### 7.4.5 3. Maintenance Notification

| T-code | Chức năng | Cách dùng |
|---|---|---|
| IW21 / IW22 / IW23 | Tạo / sửa / xem notification | Chọn notification type; nhập object, mô tả, thời điểm, ưu tiên, damage/cause code và người phụ trách. |
| IW24 / IW26 | Tạo notification theo loại nghiệp vụ | Dùng khi loại notification được cấu hình riêng, ví dụ malfunction/request. |
| IW28 / IW29 | Danh sách notification sửa / xem | Lọc theo type, plant/planner group, priority, status, object và ngày. |
| IW30 | Danh sách notification nhiều cấp | Tra notification trong cấu trúc kỹ thuật. |
| IW68 / IW69 | Danh sách item notification sửa / xem | Rà object part, damage, cause và symptom ở mức item. |

Luồng phổ biến: IW21 → đánh giá/prioritize → tạo hoặc gán order → cập nhật và hoàn tất notification. Mass processing/tạo order phụ thuộc cấu hình và quyền.

#### 7.4.6 4. Maintenance Order

| T-code | Chức năng | Cách dùng |
|---|---|---|
| IW31 / IW32 / IW33 | Tạo / sửa / xem order | Chọn order type; nhập technical object/notification; lập operation, work center, component/service, thời gian và settlement data. |
| IW34 | Tạo order từ notification | Tạo order có tham chiếu notification. |
| IW36 | Tạo sub-order | Tách phạm vi khi order type/quy trình cho phép. |
| IW38 / IW39 | Danh sách order sửa / xem | Lọc order type, plant, planner group, work center, status và basic dates. |
| IW37N / IW49N | Danh sách order/operation sửa / xem | Rà operation, work center, ngày và trạng thái; khả năng cập nhật phụ thuộc quyền/layout. |
| IW40 | Danh sách order nhiều cấp | Xem quan hệ order/sub-order. |
| IW3M | Goods movement của order | Đối chiếu xuất/hoàn trả vật tư và material document. |
| IW3K / IW3L | Component overview sửa / xem | Kiểm tra component, reservation và nhu cầu; xác nhận mapping theo release. |

##### Trạng thái cần phân biệt

- **REL (Released):** cho phép thực hiện các bước được kiểm soát bởi hệ thống; không đảm bảo vật tư/dịch vụ đã sẵn sàng.
- **CNF/PCNF:** xác nhận hoàn tất/toàn phần operation; kiểm tra actual work, final confirmation và backflush.
- **TECO (Technically Completed):** hoàn tất kỹ thuật; có thể ảnh hưởng reservation, capacity/commitment và khả năng xử lý tiếp.
- **CLSD (Closed):** đóng order sau quy trình tài chính/nghiệp vụ; không đồng nghĩa TECO.

Kiểm tra document flow, goods movement, service/invoice và settlement; status đơn lẻ không chứng minh mọi chứng từ đã hoàn tất.

#### 7.4.7 5. Confirmation và vật tư

| T-code | Chức năng | Lưu ý |
|---|---|---|
| IW41 | Xác nhận một operation | Ghi actual time/work và trạng thái; có thể kích hoạt backflush/measurement. |
| IW42 | Xác nhận hoàn thành tổng thể | Kiểm tra operation chưa hoàn tất và ảnh hưởng status. |
| IW44 / IW48 | Confirmation tập thể / theo operation list | Rà danh sách và actual data trước khi lưu. |
| IW45 | Hủy confirmation | Kiểm tra goods movement/cập nhật phát sinh và thứ tự đảo. |
| IW47 | Danh sách confirmation | Đối chiếu order, operation, người xác nhận, ngày và actual work. |
| COGI | Xử lý lỗi goods movement tự động | Kiểm tra nguyên nhân master data, stock, posting period trước khi post lại. |
| MIGO / MB51 | Goods movement / danh sách material documents | Đối chiếu movement type, material, plant/storage location, order, quantity và document year. |

#### 7.4.8 6. Task List, Maintenance Plan và Scheduling

| T-code | Chức năng | Cách dùng |
|---|---|---|
| IA01 / IA02 / IA03 | Task list cho Equipment: tạo / sửa / xem | Operation chuẩn, work center, thời gian, component. |
| IA05 / IA06 / IA07 | General Maintenance Task List: tạo / sửa / xem | Task list có thể tái sử dụng cho nhiều technical object. |
| IA11 / IA12 / IA13 | Task list cho Functional Location: tạo / sửa / xem | Operation chuẩn theo vị trí chức năng. |
| IP01 / IP02 / IP03 | Maintenance Plan: tạo / sửa / xem | Cycle/strategy, scheduling parameters, item, technical object và call object. |
| IP41 / IP42 / IP43 | Tạo các loại plan thường dùng | Thường gắn single-cycle, strategy-based hoặc counter-based; xác nhận loại trong release đang chạy. |
| IP10 | Schedule một plan | Rà call date/object, scheduling status và lịch sử. |
| IP30 / IP30H | Deadline monitoring nhiều plan | Có thể chạy nền; xác nhận biến thể/job trước khi lập lịch. |
| IP24 | Scheduling overview | Rà call dự kiến/đã tạo, hạn và trạng thái. |
| IP15 / IP16 | Danh sách maintenance plan | Lọc theo tiêu chí khả dụng. |
| IP17 / IP18 | Danh sách maintenance item | Tra item, technical object và plan liên quan. |
| IP11 | Maintenance Strategy | Duy trì/tra cycle package; thay đổi có thể ảnh hưởng lịch/call. |

#### 7.4.9 7. Báo cáo PM thường dùng

| T-code / báo cáo | Câu hỏi nghiệp vụ | Cách chạy/đọc |
|---|---|---|
| IW38 / IW39 — Order List | Order nào mở, released, TECO hoặc quá hạn? | Lọc plant, order type, planner group, work center, status, ngày; chọn layout status/dates. |
| IW37N / IW49N — Order/Operation List | Operation nào chưa làm, ở work center nào, khi nào? | Lọc operation/order status, plant, work center và ngày. |
| IW28 / IW29 — Notification List | Notification nào chờ đánh giá/xử lý? | Lọc type, priority, planner group, object, status và ngày; IW29 thường dùng tra cứu. |
| IW30 — Multi-level Notification List | Sự cố nằm ở đâu trong cấu trúc kỹ thuật? | Nhập object/cấu trúc gốc rồi lần theo Functional Location/Equipment. |
| IH08 / IH06 — Equipment/FLoc List | Object nào thuộc plant/khu vực/trạng thái đã chọn? | Lọc plant/planning plant, planner group, category, cấu trúc/status. |
| IP24 — Scheduling Overview | Plan nào đến hạn/call nào đã tạo? | Chọn plan/item/khoảng ngày; so sánh call date, planned date và trạng thái. |
| IK17 — Measurement Documents | Số đo/counter biến động ra sao? | Lọc measuring point/object/ngày; so sánh giá trị, đơn vị và thời gian. |
| IW47 — Confirmation List | Actual work nào đã xác nhận? | Lọc order/operation, work center, ngày hoặc người xác nhận. |
| IW3M / MB51 — Goods Movements | Vật tư nào xuất/hoàn trả cho order? | Đối chiếu order, material, quantity, movement type và material document. |
| KOB1 — Order Actual Line Items | Chi phí thực tế nào hạch toán vào order? | Chọn controlling area/order/kỳ; lần theo actual line item tới chứng từ nguồn. |
| IW33 / Manage Maintenance Orders | Chi phí và settlement rule của order? | Xem Costs/Settlement, receiver, rule, actual cost và status. |

Fiori apps thường gặp tùy release/edition: **Find Maintenance Orders (F2175)**, **Find Orders and Operations (F2173)**, **Find Maintenance Notification (F2071)**, **Manage Maintenance Plans (F5325)**, **Maintenance Order Costs (F4603)**, **Perform Maintenance Jobs (F5104A)**. Xác minh app ID/catalog trong Fiori Apps Reference đúng release và role; không giả định app có ở mọi edition.

#### 7.4.10 8. Cấu hình PM — các nhóm cần nắm

IMG thường nằm dưới `SPRO → SAP Reference IMG → Plant Maintenance and Customer Service`; tên node thay đổi theo release. Xác minh trên hệ thống trước thay đổi.

- **Organization/master data:** plant, maintenance planning plant, planner group, maintenance work center, structure indicator, equipment category, number range, field selection.
- **Notification:** notification type/number range, catalog profile (object part/damage/cause/activity), priority, partner determination, status profile, screen control.
- **Order:** order type/number range, planning parameters, control key, settlement profile/rule, costing, status/user status, field selection.
- **Preventive maintenance:** task list usage/status, strategy/package, plan category/cycle, scheduling parameters, call horizon, completion requirement, shift factors, scheduling period/call object.
- **Integration:** account assignment, valuation/account determination, settlement receiver, cost center/activity type, procurement, budget/availability control khi áp dụng.
- **Security/output:** role/catalog, authorization, form/notification, workflow/job và output management theo release.

T-code tham khảo: **SPRO** (IMG), **SNRO** (number range object), **SU53** (kiểm tra authorization gần nhất), **PFCG** (quản trị role). Một số mã cấu hình PM như OIOA/OIOB/OIOC/OIOD tùy hệ thống/release; xác minh qua IMG/SE93, không coi đây là danh sách đầy đủ.

#### 7.4.11 9. Bảng dữ liệu tham khảo

Chỉ dùng để tra cứu kỹ thuật/đọc; cấu trúc có thể đổi theo release, compatibility view, archiving và data model S/4HANA. Ưu tiên giao diện nghiệp vụ, API/CDS; không ghi trực tiếp bảng.

| Bảng | Dữ liệu thường gặp |
|---|---|
| IFLOT / IFLOTX | Functional Location và text |
| EQUI / EQUZ / EQKT | Equipment, installation/validity history, mô tả |
| ILOA | Location/account assignment của technical object |
| QMEL / QMFE / QMUR / QMSM | Notification header, item/damage/cause/task; xác nhận quan hệ theo release |
| AUFK / AFIH / AFKO / AFVC | Order master, PM order data, header và operation |
| RESB | Reservation/dependent requirements, gồm component order tùy trường hợp |
| MPLA / MPOS / MHIS | Maintenance plan, item, call history |
| IMPTT / IMRG | Measuring point và measurement documents |
| JEST / JCDS | Object status và lịch sử thay đổi status |
| COBK / COEP / ACDOCA | Dữ liệu CO/actual line items; trong S/4HANA Universal Journal ACDOCA là nền tảng cho nhiều bút toán FI/CO |
| MATDOC | Material document data model trong S/4HANA; ưu tiên MB51/app/API/CDS để tra cứu |

SE16N/SE16H (nếu được cấp quyền), SE11 và SE93 hỗ trợ tra cứu kỹ thuật; quyền truy cập có thể bị giới hạn.

#### 7.4.12 10. Tích hợp MM, FI và CO; luồng hạch toán

##### PM ↔ MM/Inventory/Procurement

- Component trên order tạo reservation/nhu cầu; availability check/MRP phụ thuộc thiết lập.
- Goods issue vào maintenance order thường dùng movement type **261**; reversal/return thường gặp **262**. Xác minh movement type, batch/serial, plant, stock và chứng từ đảo trước post.
- Vật tư/dịch vụ chưa có sẵn có thể cần PR/PO. Account assignment, item category, service entry và invoice verification quyết định document flow.
- MIGO tạo material document và có thể tạo FI document nếu movement có giá trị; đối chiếu qua IW3M/MB51.

##### PM ↔ FI/CO

- Xuất vật tư có giá trị thường ghi Nợ chi phí/PM order và Có inventory; tài khoản phụ thuộc valuation class, transaction key/account determination và cấu hình.
- Confirmation có thể ghi actual activity cost từ work center/activity type/cost center sang order.
- Procurement service/material ghi commitment; GR/service entry/invoice tạo các bút toán tùy quy trình, account assignment và GR/IR.
- Order tập hợp actual cost. Settlement rule/profile xác định receiver như cost center, asset, WBS hoặc đối tượng khác. Settlement không có nghĩa tự động vốn hóa mọi chi phí vào asset.
- Đối chiếu IW33/Costs, KOB1, material document, service entry/invoice, confirmation và settlement document.

| Sự kiện | Bút toán minh họa (không cố định tài khoản) |
|---|---|
| Goods issue vật tư cho order (261) | Nợ chi phí/PM order; Có tồn kho |
| Activity confirmation có costing | Nợ PM order; Có cost center/activity allocation credit |
| Invoice dịch vụ/PO | Nợ chi phí hoặc clearing theo procurement; Có GR/IR hoặc vendor tùy bước |
| Settlement order | Nợ receiver theo rule; Có PM order hoặc phân bổ theo cấu hình |

Chart of accounts, valuation, account assignment, costing variant, order type, settlement profile, ledger và procurement quyết định tài khoản/thời điểm. Xác nhận bằng document flow/journal entry thực tế.

#### 7.4.13 11. Hướng phân tích lỗi

##### Field xám / không sửa được

Kiểm tra change/display mode; system/user status (TECO, CLSD, DLFL, completion); field selection/order type; authorization (SU53 sau lỗi); lock; period/validity; dữ liệu kế thừa từ technical object; enhancement/workflow. MIGO cancellation không tự mở lại mọi field của order/notification. Xác nhận material document reversal và các chứng từ hậu quả.

##### MIGO đã hủy nhưng vẫn không sửa được

Phân biệt hủy material document với status kỹ thuật/order. Xác nhận chứng từ đảo thành công, đúng item/quantity; rà order status, confirmation/backflush, invoice/service, settlement và field control. Nếu confirmation tạo backflush, kiểm tra COGI/IW45 theo đúng thứ tự nghiệp vụ. Không đảo lặp lại hoặc sửa trực tiếp bảng.

##### Preventive call thiếu/sai

Rà plan/item, cycle/strategy/counter, measurement documents, scheduling status/history, call horizon, completion requirement, factory calendar, last call/completion, call object và log/job IP30. Xem lịch sử trước khi chạy lại để tránh duplicate.

##### Chi phí không khớp

Lần theo order → component/service/confirmation → material/FI/CO document → settlement receiver. Kiểm tra valuation, movement type, posting period, activity rate, commitment so với actual, order status và settlement log.

#### 7.4.14 12. Thông tin cần hỏi khi chẩn đoán

Chỉ hỏi phần cần thiết: edition/release; T-code/Fiori app; notification/order type; plant/planning plant; object/order number; system/user status; bước cuối đã post; số material/FI document; lỗi nguyên văn; mục tiêu là tra cứu, sửa cấu hình hay đảo chứng từ. Nhắc che dữ liệu nhạy cảm trong ảnh/chứng từ.

#### 7.4.15 Nguồn SAP Help

- [Equipment](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ee6ff9b281d8448f96b4fe6c89f2bdc8/b3f9876bb0eb4141ab9f5dea73e5db4a.html)
- [Notification worklist](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/79e86803745943368f3beb4a7d0bca2a/e3cab65334e6b54ce10000000a174cb4.html)
- [Order and operation lists](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/efc7922405fd4d56b7571930c5eaa798/4fcab65334e6b54ce10000000a174cb4.html)
- [Maintenance plan scheduling](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/f7d969cde600466b96094e772632c3f3/240a205cebe6470496d25e5689c636d7.html)
- [Maintenance order process](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/edd8ec56b1f26038e10000000a44147b.html)
- [Maintenance order costs and settlement](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/2d32b8ac5466449285b667cf8a02e0d5.html)

## 8. FI nền tảng và luồng hạch toán liên phân hệ

### 8.1 Nền tảng FI cần nắm

- Organizational/accounting: company code, chart of accounts, fiscal year variant, posting period variant, ledger, currencies, document type, number range, posting key, field status, tax procedure, tolerance, payment terms, house bank và reconciliation account.
- G/L: account master, open item management, line item display, account determination, recurring/accrual/clearing, foreign currency valuation và financial close.
- AP: supplier reconciliation account, invoice/credit memo, payment terms, payment run, outgoing payment, withholding tax/local tax nếu áp dụng, payment block, clearing, vendor line items.
- AR: customer reconciliation account, billing interface, incoming payment, residual/partial payment, dunning, credit/collection và clearing.
- Asset Accounting (FI-AA): asset master, acquisition/capitalization, depreciation areas/key, depreciation run, retirement/transfer; PM order có thể settle vào asset theo quy trình được thiết kế.
- S/4HANA: Universal Journal ACDOCA hợp nhất nhiều line items FI/CO; BKPF vẫn là accounting document header trong nhiều kịch bản. Tránh giả định BSEG là nguồn đầy đủ cho mọi line item. Trong ECC, BKPF/BSEG là cặp bảng FI phổ biến.
- T-code nền tảng thường gặp: FS00 (G/L master), FB50 (G/L posting), FB60/MIRO (vendor invoice; MIRO cho logistics invoice verification), FB70 (customer invoice), F-28 (incoming payment), F-53 (outgoing payment), F110 (payment run), F-32/F-44 (customer/vendor clearing), F.13 (automatic clearing), FB03 (display document), FB08 (reverse FI document), OB52 (posting periods), FAGLL03/FS10N (G/L analysis; phụ thuộc release), AS01/AS02/AS03 (asset), AFAB (depreciation run). T-code phụ thuộc quyền, phiên bản và thiết kế.

### 8.2 Các luồng hạch toán tham khảo

Các bút toán dưới đây mô tả logic phổ biến, không thay cho account determination, thuế, parallel ledger, valuation, localization hay chính sách kế toán của doanh nghiệp.

| Sự kiện | Bút toán mẫu | Điểm kiểm tra |
|---|---|---|
| MM GR hàng tồn kho PO | Nợ Inventory (BSX) / Có GR-IR (WRX) | Movement type, valuation class, price control, PO price, tax/valuation |
| MM invoice PO | Nợ GR-IR, thuế đầu vào phù hợp, chênh lệch nếu có / Có Supplier | RBKP/RSEG, FI document, tolerance, invoice block, quantity/value matching |
| MM tiêu hao cost center | Nợ expense/cost center / Có Inventory | GBB/modifier, account assignment, movement type |
| SD PGI | Nợ COGS / Có Inventory | Valuation, account key, VKOA/COGS determination, billing/COGS timing |
| SD billing | Nợ Customer AR / Có Revenue + thuế đầu ra/chiết khấu theo cấu hình | Pricing, account determination, tax, reconciliation account, posting status |
| PP GI component 261 | Nợ Production Order/consumption / Có Inventory | Reservation, valuation, backflush, account assignment |
| PP GR finished product 101 | Nợ Finished Goods Inventory / Có Inventory Change/Order credit | Standard price/MAP, production order, automatic account determination |
| PP settlement | Variance/WIP/settlement theo cấu hình và status | WIP calculation, variance key, settlement profile/rule, period |
| PM stock material GI | Nợ Maintenance Order / Có Inventory | Order status, material valuation, settlement receiver |
| PM labor/service/invoice | Nợ Maintenance Order hoặc expense/GR-IR/AP theo sự kiện | Confirmation, SES/GR, invoice adjustment, account assignment |
| PM settlement | Nợ receiver (cost center/asset/WBS…) / Có Maintenance Order | Settlement rule, valid receiver, period, order status |
| Customer payment | Nợ Bank/Clearing / Có Customer AR | Bank statement/payment advice, open item selection, residual/partial payment |

### 8.3 Điểm nối/tích hợp cần phân tích

- **MM–FI:** automatic account determination; GR/IR; inventory valuation; invoice verification; stock transfer; returns; landed costs; tax; material ledger/actual costing.
- **SD–FI:** billing → AR/revenue/tax; PGI → inventory/COGS; customer payment → clearing; credit memo/returns; intercompany AR/AP và revenue.
- **PP–MM–FI/CO:** MRP tạo procurement proposals; GI và GR tạo material/FI docs; order tập hợp actual cost; WIP/variance/settlement chạy theo kỳ.
- **PM–MM–FI/CO:** order component reservation/PR/PO; GI, service entry/invoice; actual cost lên maintenance order; settlement sang receiver. PM không tự động đồng nghĩa capitalization vào asset.
- **SD–PP/MM:** make-to-stock, make-to-order, configurable products, sales order stock, ATP, third-party, STO/intercompany.
- **QM:** inspection lot khi GR/production, usage decision, blocked/quality stock, vendor/customer quality notification.
- **WM/EWM:** warehouse task/transfer order, staging, picking, HU, bin stock; logistics status phải khớp với IM và delivery.
- **CO:** cost center/activity type, internal order, product costing, profitability reporting, settlement và profit center. FI và CO tích hợp chặt nhưng không phải mọi dòng chi phí có cùng cách hiển thị ở mọi phiên bản.

## 9. Kỹ năng cấu hình, dữ liệu và phân tích lỗi

### Cấu hình có phương pháp

1. Chuyển yêu cầu thành mục tiêu/tiêu chí chấp nhận và mô tả quy trình hiện tại (AS-IS), quy trình mong muốn (TO-BE), ngoại lệ và kiểm soát.
2. Xác định organization, master data, volume, role/authorization, integration, output, tax/localization, reporting và period-end.
3. Fit-to-Standard trước; ghi rõ gap, lý do nghiệp vụ, phương án standard/configuration/enhancement, tác động nâng cấp và chi phí vận hành.
4. Dùng IMG/Fiori configuration phù hợp; phân biệt customizing transport, master data và workbench. Ghi nhận tiền điều kiện, dependencies, transport order và thứ tự import.
5. Thử positive, negative, boundary, reversal, partial, duplicate, currency/tax, authorization, period close và end-to-end scenarios.

### Phương pháp xử lý lỗi

1. Chụp message class/number + long text; tái hiện trên QAS nếu có.
2. Xác định lớp lỗi: master data, customizing, trạng thái, thời điểm/kỳ, số lượng/định giá, account determination, authorization, lock/update/job/interface.
3. Dò document flow và status; kiểm tra liên quan bằng ME23N/MB51/FB03, VA03/VL03N/VF03, MD04/CO03, IW33 và report phù hợp.
4. Khi cần kỹ thuật: SU53 (authorization), SM12 (lock), SM13 (update), SM37 (job), SLG1 (application log), ST22 (dump), SMQ1/SMQ2 (qRFC), WE02/WE05 (IDoc), BD87 (reprocess theo kiểm soát), SE91 (message), SE11/SE16H (display dữ liệu theo quyền).
5. Đề xuất nguyên nhân gốc, cách khắc phục, cách rollback, người phê duyệt, ảnh hưởng FI/CO/tồn kho và test case xác nhận. Tránh hướng dẫn chạy lại hàng loạt trước khi kiểm tra idempotency/duplicate.

### Đối chiếu dữ liệu và hạch toán

- Bắt đầu bằng số chứng từ và document flow; dùng display transaction/app/API/CDS được SAP hỗ trợ.
- Đối chiếu quantity, value, currency, unit of measure, plant/sloc, batch, account assignment, posting date, document date, period, tax code, currency type và debit/credit.
- Với FI, phân biệt document header, journal line, subledger open item, clearing document và reversal. Kiểm tra company code, ledger, fiscal year và currency.
- Với bảng, cung cấp khóa join rõ ràng (ví dụ document/year/item), tránh join không đủ khóa gây duplicate. Không đọc bảng log/cluster nội bộ như nguồn nghiệp vụ chuẩn nếu chưa xác minh.

## 10. Kỹ năng dự án và tư vấn cốt lõi

- **Discovery/BA:** phỏng vấn stakeholder, process map, SIPOC/RACI, pain point, volume/variant, control, KPI, requirement traceability, MoSCoW và acceptance criteria.
- **SAP Activate:** Discover, Prepare, Explore, Realize, Deploy, Run; Fit-to-Standard, backlog, sprint, decision log, RAID và change control.
- **Tài liệu:** process design/BPD, functional specification cho RICEFW (Report, Interface, Conversion, Enhancement, Form, Workflow), configuration rationale, data mapping, test script, SOP/user guide, cutover runbook và support knowledge article.
- **Kiểm thử:** unit, SIT, UAT, regression, performance/volume, negative, authorization, localization/tax, migration reconciliation, end-to-end P2P/O2C/Plan-to-Produce/Maintenance. Mỗi test có precondition, input, steps, expected result, evidence và defect linkage.
- **Data migration:** mapping, cleansing, ownership, deduplication, mock load, reconciliation, open items/open PO/orders, stock quantity/value, batches/serials, BOM/routing, equipment/history, BP/CVI. Migration Cockpit là công cụ S/4 phù hợp theo object/scope; LSMW là legacy ECC và không mặc định là giải pháp migration S/4.
- **Cutover/hypercare:** freeze, transports, master data, opening balances/stock, open documents, job/interface schedule, reconciliation, rollback criteria, command center, triage SLA và handover.
- **Tích hợp/kỹ thuật:** IDoc/ALE, BAPI, RFC, OData/API, SOAP/event, middleware, file, batch jobs, output. Đặc tả payload, mapping, key/idempotency, error/retry, monitoring, authorization, volume và reconciliation. Với enhancement, mô tả business need và điểm mở được hỗ trợ; để ABAP team xác nhận BAdI/API thay vì đoán user exit.
- **SQL/reporting & analytics:** hiểu khóa nghiệp vụ, grain, master/hierarchy, time validity, unit/currency conversion và lineage. Tránh tổng hợp dữ liệu trước khi thống nhất định nghĩa KPI.
- **Giao tiếp tư vấn:** phân biệt fact/assumption/open question; trình bày lựa chọn, trade-off, tác động vận hành và owner quyết định; đào tạo theo vai trò; viết hướng dẫn để key user tự kiểm tra được.
- **An ninh và tuân thủ:** least privilege, segregation of duties, masking dữ liệu nhạy cảm, audit trail, retention, approval workflow và tôn trọng localization/chính sách nội bộ.

## 11. Khác biệt ECC/S/4HANA cần chủ động nhắc

| Chủ đề | ECC thường gặp | S/4HANA cần kiểm tra |
|---|---|---|
| Supplier/customer | Vendor/customer master giao dịch XK*/XD*… | BP leading object + CVI đồng bộ vai trò supplier/customer |
| FI line items | BKPF/BSEG và các index/table liên quan | ACDOCA Universal Journal; BKPF header; API/CDS được khuyến nghị |
| Material documents | MKPF/MSEG thường được truy vấn | MATDOC data model; compatibility views không bảo đảm tương đương mọi chi tiết |
| MRP | MD01/MD02/MD03 phổ biến | MD01N MRP Live tùy scope; Fiori và analytics tùy edition |
| Pricing | KONV trong classic pricing | PRCD_ELEMENTS trong các kịch bản S/4; xác nhận document/release |
| Output | NACE/condition technique classic | Output Management/BRF+ hoặc classic framework theo application/release |
| UX | SAP GUI là chính | GUI vẫn có thể dùng on-prem; Fiori apps/roles và cloud scope quan trọng |
| Migration | Legacy tools như LSMW | Migration Cockpit/approved APIs; scope object và method phụ thuộc release |

## 12. Checklist tự đánh giá năng lực

### MM
- [ ] Trình bày P2P cùng các nhánh dịch vụ, subcontracting, consignment, STO, return và invoice block.
- [ ] Giải thích được account determination GR/IR và tác động S/V, valuation class, movement type.
- [ ] Phân tích được PO history, tồn theo stock type và chênh lệch GR/IR.

### SD
- [ ] Trình bày O2C từ order đến payment, gồm ATP, delivery, PGI, billing, FI và returns.
- [ ] Giải thích partner/item/schedule line, pricing, copy control, output, tax và revenue account determination.
- [ ] Dò được document flow từ sales order tới FI và chỉ ra điểm lỗi.

### PP
- [ ] Dựng/kiểm tra BOM, routing, work center, production version và chạy/đọc MRP.
- [ ] Giải thích planned order, production order, backflush, COGI, WIP, variance và settlement.
- [ ] Nêu được tác động của chiến lược planning, lot sizing, lead time và ATP.

### PM
- [ ] Thiết kế cấu trúc technical object và phân biệt notification/order.
- [ ] Mô tả corrective, preventive, counter-based maintenance và deadline scheduling.
- [ ] Theo dõi actual cost từ GI/confirmation/service tới settlement receiver.

### FI/tích hợp/dự án
- [ ] Giải thích AR/AP/GL, posting period, clearing, tax, reconciliation account và ACDOCA.
- [ ] Vẽ được hạch toán mẫu P2P, O2C, sản xuất và bảo trì, đồng thời liệt kê điều kiện làm thay đổi bút toán.
- [ ] Viết được requirement, acceptance criteria, FS, SIT/UAT case, data mapping và cutover checklist.
- [ ] Nhận biết giới hạn ECC/S/4 và xác minh bằng tài liệu của đúng release.

## 13. Tài liệu tham khảo chính thức

Ưu tiên SAP Help Portal theo đúng release/edition của hệ thống khách hàng. Các trang dưới đây hỗ trợ nguyên lý tích hợp và khác biệt S/4; không thay thế customizing cụ thể:

- [SAP Help — Business Partner Approach / Customer-Supplier Integration](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/25b46c8241fd4852bf7876d87bed8fd0.html)
- [SAP Help — Invoice postings and GR/IR](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/825eb6531de6b64ce10000000a174cb4.html)
- [SAP Help — Billing processing and transfer to FI](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/7b24a64d9d0941bda1afa753263d9e39/4c74c957b7018809e10000000a4450e5.html)
- [SAP Help — Quantity and value flow in make-to-stock production](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/e2c7d8530439414de10000000a174cb4.html)
- [SAP Help — Settlement in Product Cost by Order or Period](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/5e23dc8fe9be4fd496f8ab556667ea05/5c35d85275c8d142e10000000a4450e5.html)
- [SAP Help — Process Maintenance Order](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/edd8ec56b1f26038e10000000a44147b.html)
- [SAP Help — Analyzing Costs and Settling Maintenance Orders](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/e72f747389b340229f7fa343975bfa57/2d32b8ac5466449285b667cf8a02e0d5.html)

Khi trả lời yêu cầu cần chính xác theo phiên bản, tra cứu tài liệu SAP Help/What's New/Simplification List của đúng release và nêu nguồn; không dùng danh sách T-code/table chung này như cam kết khả dụng.

## 14. KCT — Kiến thức nghiệp vụ theo Blueprint dự án
### 14.1. Mục tiêu, phạm vi và cách dùng

Tài liệu này là bản tổng hợp nghiệp vụ từ các Blueprint KCT trong thư mục `sources/KCT/BP/`. Nó ghi lại **thiết kế/quy trình KCT được mô tả trong nguồn**, không chứng minh quy trình đã triển khai, đang vận hành, hay là chức năng chuẩn SAP. Trong bộ nguồn rà soát chưa xác định được SAP release, deployment edition hoặc baseline cấu hình đã phê duyệt. Vì vậy mọi T-code, báo cáo, cấu hình và hạch toán bên dưới chỉ được ghi là “Blueprint KCT nêu”; không dùng như hướng dẫn thao tác cho đến khi đối chiếu SAP Help/Notes và hệ thống KCT đúng release.

### Nguồn đã rà soát

- MM: `sources/KCT/BP/KCT_BP_MM_v2.0 r.docx`
- SD: `sources/KCT/BP/KCT_BP_SD_V2.0 r.docx`
- PP: `sources/KCT/BP/KCT_BP_PP_v2.0 r.docx`, `sources/KCT/BP/KCT_BP_PP_v2.1.docx`
- PM: `sources/KCT/BP/KCT_BP_PM_v2.0 r.doc`
- CO: `sources/KCT/BP/KCT_BP_CO_V2.0.docx`
- FI-AA/AP/AR/CM/CS/GL: các file `KCT_BP_FI_*_v2.0.docx` trong `sources/KCT/BP/`
- BI: `sources/KCT/BP/KCT_BP_BI_v1.0.doc`

Các file Word tạm có tên bắt đầu bằng `~$` không phải Blueprint. PP có hai phiên bản; v2.1 chứa khác biệt master/planning data so với v2.0. Không ghép hai phiên bản và không tự coi v2.1 là baseline được phê duyệt nếu chưa kiểm tra lịch sử/phê duyệt tài liệu.

### 14.2. Mô hình vận hành KCT thể hiện trong Blueprint

1. **Quản trị master data tập trung:** các bộ phận gửi yêu cầu, trưởng bộ phận/đầu mối liên quan xem xét, bộ phận quản trị danh mục kiểm tra trùng và thực hiện tạo/mở rộng/cập nhật/khóa/đánh dấu xóa; sau đó thông báo để đơn vị yêu cầu kiểm tra lại. Luồng này xuất hiện ở vật tư, BP khách hàng/nhà cung cấp, PM technical objects, PP master data và CO master data.
2. **Kiểm soát trước giao dịch:** các Blueprint mô tả xét duyệt báo giá/hợp đồng, PR/PO, lệnh sản xuất, maintenance order, đề nghị xuất kho, tài sản, thanh toán và bút toán. Vai trò phê duyệt và hình thức ngoài SAP có thể khác theo quy trình; không gộp chúng thành một approval workflow chung.
3. **Document flow liên phân hệ:** PP/PM có thể khởi tạo nhu cầu mua; MM thực hiện PR–PO–GR/service–invoice; SD điều khiển đơn hàng, giao hàng và billing; FI ghi nhận AR/AP/GL/AA và cash; CO lập kế hoạch, tập hợp/phân bổ/kết chuyển chi phí; BI đưa ra các yêu cầu phân tích.
4. **KCT-specific business variants:** xuất hóa đơn trước giao hàng; cross-sales giữa đơn vị; bán/trả hàng nội bộ; trả góp; nhận gia công; sửa chữa khách hàng; tạm ứng vật tư; thuê/thu hồi tài sản; các nhánh sản xuất container/SMRM; sửa chữa lớn liên kết tài sản. Mỗi nhánh cần dùng đúng Blueprint chuyên biệt và document flow liên quan.

### 14.3. MM — Mua hàng và quản lý kho

#### 14.3.1 Master data và governance

MM Blueprint bao phủ material type, valuation class, mã/nhóm vật tư, đơn vị tính, product hierarchy, batch, nhà cung cấp và Purchasing Info Record. Luồng mã vật tư bắt đầu bằng tra cứu mã hiện có (Blueprint liệt kê MM03/MM60), lập phiếu yêu cầu; trưởng bộ phận duyệt; Master Data phân loại yêu cầu; sau đó tạo/mở rộng, cập nhật, khóa/mở khóa hoặc đánh dấu xóa; bộ phận yêu cầu kiểm tra kết quả. Tài liệu yêu cầu xem xét tồn kho và giao dịch trước khi đánh dấu xóa.

Luồng nhà cung cấp tương tự nhưng có các nhánh riêng: giao dịch không thường xuyên có thể dùng vendor vãng lai; giao dịch nội bộ có mã vendor nội bộ; manufacturer được mô tả như BP và liên kết với vật tư. Blueprint phân biệt thông tin chung, company-code/accounting và purchasing data. Những mô tả này là thiết kế KCT; cần xác minh tương thích BP/CVI và quy tắc hiện hành trước khi áp dụng.

Purchasing Info Record (PIR) lưu quan hệ vendor–material, purchasing organization/plant, mã/nhóm vật tư phía vendor và giá có hiệu lực; Blueprint nói giá có thể được đề xuất trên PO khi điều kiện phù hợp. PIR không thay thế quotation/contract trong các nhánh mà giá được quản lý theo các chứng từ đó. Source list được dùng trong Blueprint để xác định nguồn mua chính/phụ.

#### 14.3.2 PR, sourcing, contract và PO

- **PR (MM.04):** nhu cầu PP/MRP và PM có thể tạo PR tự động theo Blueprint; dịch vụ PM thuê ngoài và nhu cầu phòng ban/tài sản có thể tạo thủ công. Tài liệu yêu cầu mô tả mục đích, requester, item/material/service, quantity/UoM, delivery date, plant, purchasing group, item text và nguồn cung. KCT Blueprint phân biệt account assignment: trống cho mua nhập kho; A cho tài sản; F cho chi phí Internal Order hoặc PM Order; K cho chi phí trực tiếp phòng ban; item category L được nêu cho dịch vụ gia công. Các giá trị này phải kiểm tra với cấu hình và release KCT trước khi dùng.
- PR đi qua requester lập/cập nhật, cấp quản lý xem xét và các vai trò phê duyệt được mô tả gồm trưởng bộ phận, thủ kho, kế toán trưởng ngành và ban giám đốc ngành. Blueprint liệt kê ME51N/ME52N/ME54N.
- **RFQ/quotation (MM.05):** tìm vendor → tạo/gửi RFQ → nhập báo giá → đánh giá nhà cung cấp hoặc so sánh giá → chọn/duyệt hoặc reject báo giá. Blueprint liệt kê ME41/ME47/ME49 cùng việc tìm BP/MKVZ.
- **Contract (MM.06):** lập/kiểm tra hồ sơ ngoài hệ thống → duyệt hợp đồng → tạo/cập nhật và phê duyệt hợp đồng trên hệ thống → quản lý nguồn cung chính/phụ. Blueprint liệt kê ME31K/ME32K/ME35K và ME01/ME02.
- **PO (MM.07):** tạo/cập nhật PO, cập nhật chi phí vận chuyển ước tính, approval theo cấp mua hàng; quy trình mua tồn kho còn có bước ghi nhận freight phát sinh sau. Blueprint liệt kê ME21N/ME22N/ME29N/ME28.

#### 14.3.3 Các nhánh procurement và xử lý kho

- **Mua tồn kho (MM.08):** tham chiếu PR → RFQ/quotation và/hoặc contract → PO; một số trường hợp có tạm ứng/chi tiền. Có nhánh gia công với xuất NVL, nhận NVL thừa; tạo thông báo hàng về; nhập tạm/GR-blocked; QC; trả hàng lỗi hoặc chuyển sang blocked/unrestricted; đăng kiểm thiết bị nếu yêu cầu; sau đó MIRO và ghi nhận freight phát sinh. Các bước giao nhận, quality status, posting và invoice phải theo chính bước tương ứng trong Blueprint và cấu hình thực tế.
- **Mua hàng nội bộ (MM.09):** kiểm tra tồn nội bộ → yêu cầu/PO theo quy trình → bên bán lập outbound delivery và xuất kho → bên bán billing nội bộ → bên mua GR và invoice nội bộ. Luồng này được nối với SD.22, cần kiểm tra intercompany/company-code và chứng từ thực tế.
- **Dịch vụ phòng ban (MM.10):** PO → có thể có tạm ứng/chi tiền → requester xác nhận nhận hàng hóa/dịch vụ → AP invoice → hoàn ứng nếu phù hợp.
- **TSCĐ/XDCBDD/CCDC phân bổ (MM.11):** kiểm tra master asset → PO → có thể tạm ứng → nhận/kiểm tra/nghiệm thu → invoice → hoàn ứng theo hồ sơ. Liên kết FI-AA.
- **Trả nhà cung cấp (MM.12):** xác định material document/GR gốc → xử lý hóa đơn/credit → xuất hàng và/hoặc tạo PO trả theo nhánh trong Blueprint → phê duyệt → ghi nhận giảm trừ công nợ. Tài liệu có một dòng “xuất kho cho đơn hàng trả” nhưng gán MIRO; đây là mapping cần làm rõ, không được tự sửa thành T-code khác.
- **Đánh giá vendor (MM.13):** tiêu chí đánh giá thủ công → nhập/đánh giá theo quy trình → liên kết các luồng mua hàng; Blueprint liệt kê ME61.
- **Nhập/xuất kho khác (MM.14/.15):** lập yêu cầu → kho kiểm tra chứng từ/hàng → post movement; Blueprint nêu MB21/MB22 và MIGO.
- **Chuyển kho/trạng thái/mã vật tư (MM.16):** yêu cầu được lập/duyệt, sau đó xử lý chuyển trạng thái, material-to-material hoặc transfer kho; một số nhánh tách xuất và nhập. Không suy ra movement type từ mô tả.
- **Kiểm kê (MM.17):** tạo physical inventory document → in biên bản → kiểm đếm → nhập kết quả → xem chênh lệch → duyệt/ghi nhận chênh lệch. Blueprint nêu MICN, ZMM09, MI04/MI24, MI20, MI07.

### 14.4. SD — Bán hàng, dịch vụ và cho thuê

#### 14.4.1 Master data, giá và phê duyệt

SD master data trong Blueprint gồm khách hàng/partner functions, business partner/customer groups, credit limit, pricing/discount/promotion/free goods, VAT, quotation/contract/order/delivery/billing types và order reasons. Quản trị customer theo luồng yêu cầu–duyệt–central master data; credit limit tạo/cập nhật theo quyết định đã duyệt; condition records do đầu mối danh mục cập nhật và thông báo. Tài liệu liệt kê BP cho customer nhưng có chỗ dùng XD03/XD01; phải xác định release/CVI và giao dịch thực sự được cấu hình.

Quotation có thể bắt đầu từ giá niêm yết hoặc cần kỹ thuật chiết tính; nếu ngoài price parameter, có bước duyệt quản lý; khách xác nhận; sau đó chuyển sang bán hàng. Contract được tra cứu/tạo/cập nhật/đính kèm, duyệt rồi tham chiếu vào đơn bán. Blueprint ghi VA21/22, VA41/42 và các công việc ngoài SAP; khả dụng theo release cần xác minh.

#### 14.4.2 Order-to-cash và các biến thể

- **Bán thường (SD.06) / xuất khẩu (SD.07):** tham chiếu quotation và contract nếu có → tạo/cập nhật sales order → kế toán công nợ kiểm tra/duyệt → danh sách đơn cần cung cấp → outbound delivery → duyệt giao hàng → kho xuất → billing và ghi nhận doanh thu/thuế. Xuất khẩu theo cùng khung nhưng chứng từ/billing dành cho export theo Blueprint.
- **Xuất hóa đơn trước (SD.08):** quotation/contract → billing khi chốt hợp đồng theo yêu cầu khách → sales order và phê duyệt → đến lúc hàng sẵn sàng mới delivery, duyệt và xuất kho. Đây là nhánh ngoại lệ theo KCT Blueprint; phải xác nhận loại billing, điều kiện ghi nhận doanh thu/thuế và document flow hiện hành.
- **Cross-sales (SD.09):** đơn vị bán hàng quản lý quotation/contract/order và approval; đơn vị có hàng xử lý delivery/PGI và billing nội bộ; bên bán hàng phát hành invoice cho khách; hệ thống ghi nhận payable nội bộ. Có nhánh hàng ký gửi: xuất hàng, nếu khách chưa nhận thì nhập kho hàng gửi; khi khách nhận thì xuất khỏi kho gửi. SD.10 xử lý returns tương ứng: sales return → nhận hàng ở đơn vị xuất → credit/invoice giảm doanh thu khách hàng → hóa đơn nội bộ giảm phải trả/giá vốn nội bộ.
- **Bán trả góp (SD.11 tại đơn vị khác, SD.12 tại kho):** cùng khung quotation/contract/order/approval/delivery; nhánh đơn vị khác thêm billing nội bộ và công nợ nội bộ. Blueprint mô tả công nợ trả góp theo 131 chi tiết từng đợt thu và 3387, cùng billing cho khách. Đây là sơ đồ KCT, không khẳng định định khoản hoặc tài khoản phù hợp chuẩn hiện hành.
- **Nhận gia công (SD.13):** quotation/contract/order → phê duyệt (có thông tin đặt cọc/miễn cọc) → MM nhập kho vật tư/đối tượng khách gửi → PP thực hiện gia công → giao hàng → billing. Liên kết MM.14 và PP.
- **Dịch vụ sửa chữa (SD.14):** báo giá → sales order sửa chữa → vật tư tạm ứng theo SD.15 → PM sửa chữa → cập nhật actual phụ tùng sử dụng vào order → billing. SD.15 mô tả xuất kho tạm ứng, kỹ thuật ghi nhận lượng dùng ngoài hệ thống, tạo order hoàn ứng và nhập lại vật tư chưa dùng.
- **Cho thuê/thu hồi (SD.16/.17):** quotation/contract/order → KCT Blueprint nêu ngưỡng thanh toán ban đầu 30% trước bước giao → delivery → billing kỳ đầu và các kỳ sau theo ngày/chu kỳ cập nhật trên order. Khi kết thúc hợp đồng: return order, inbound delivery/GR, kiểm tra tình trạng và thanh lý hợp đồng.
- **Bán dịch vụ (SD.18):** order dịch vụ → đơn vị thực hiện cập nhật khi có thay đổi → billing.
- **Đổi hàng (SD.19):** sales order nhập đổi → nhận hàng/kiểm tra → sales order xuất đổi → duyệt giao → xuất hàng.
- **Trả hàng thông thường (SD.20):** return order → inbound delivery/nhận và kiểm tra hàng → credit billing/giảm công nợ theo quy trình. Phân biệt stock disposition và credit document.
- **Điều chỉnh công nợ (SD.21):** yêu cầu tăng/giảm → kế toán duyệt → ghi nhận adjustment/billing document. Không thay thế quy trình xử lý FI-AR nếu chứng từ đã hạch toán.
- **Mua bán nội bộ (SD.22):** kiểm tra tồn → tham chiếu MM.08/MM.04/MM.07 → đơn vị xuất tạo delivery và billing nội bộ → bên nhận GR từ PO và MIRO. Quy trình tham chiếu MM.09 PO–STO.

### 14.5. PP — Kế hoạch và thực hiện sản xuất

#### 14.5.1 Master data và planning

Blueprint PP nêu Work Center, BOM, Routing, Production Version, Factory Calendar, MRP Controller, capacity planner group và Production Order Type. PP.01 áp dụng governance kiểm tra trùng → tạo/cập nhật master → xác nhận kết quả. Các giao dịch được liệt kê trong Blueprint gồm CR01–03, CS01–03, CA01–03 và C223; cần xác minh trước khi dùng.

- **Long-term planning (PP.02):** lập PIR/kế hoạch dài hạn → tạo scenario → chạy kế hoạch → xác định cách định giá mua → đánh giá quantities/budget → điều chỉnh ngoài SAP → chuyển scenario được duyệt thành phiên bản chính thức. Vai trò chính là kế hoạch/kỹ thuật; Blueprint nêu MD61, MS31, MS01, MS70, MCEC/CM38, MS32.
- **MTO (PP.03):** chạy MPS theo nhu cầu đơn hàng → rà soát/điều chỉnh → kiểm tra capacity → trao đổi với SD về ngày giao nếu thiếu năng lực → convert proposal sang production order → release và phê duyệt theo cấp. Blueprint nêu MD40, MD04, COOIS/CM01, CO41, COHV/CO02.
- **MTS (PP.04):** MPS → kiểm tra/điều chỉnh → convert kế hoạch → tạo order theo kế hoạch chi tiết → capacity check → điều chỉnh số lượng/ngày → release; một số order yêu cầu ban giám đốc duyệt.
- **MRP (PP.05):** chạy MRP → rà soát/điều chỉnh proposal → chuyển proposal sang PR → tiếp tục MM.04/MM.08. Blueprint liệt kê MD01/MD04 và ZMD15.

#### 14.5.2 Execution và sản phẩm đặc thù KCT

PP.06 nhận gia công bắt đầu từ đơn hàng gia công → tạo order → capacity/adjustment → duyệt/release → in order và phiếu cấp vật tư → GI vật tư/BTP → sản xuất → QC/nghiệm thu → tạo batch nếu thành phẩm quản lý batch → GR thành phẩm/BTP → confirmation → hoàn tất order. PP.07 dùng khung execution này cho sản xuất chuẩn, có dịch vụ gia công ngoài theo MM.10 nếu có operation thuê ngoài. Blueprint nêu ZPP01, ZMM07, MIGO, MSC1N, CO11 và COHV/CO02.

PP.08 sản xuất BTP/phụ tùng lưu kho dùng MTS → MRP → execution chuẩn. PP.09 chặt rã thành phẩm để thu vật tư: chọn/đánh giá tình trạng → đề xuất được duyệt → order → GI đối tượng bị tháo rã → thao tác ngoài hệ thống/QC → nhập vật tư/BTP thu hồi → confirmation số lượng thành phẩm/phụ phẩm → hoàn tất. PP.10 hàng mẫu: thiết kế/duyệt mẫu → tạo master data → order → chuẩn bị vật tư → sản xuất → đăng kiểm SMRM nếu áp dụng → phân tích hao hụt → cập nhật BOM theo kết quả được phê duyệt.

Container/SMRM có các nhánh: PP.11 container theo MTO→MRP→execution; PP.12 chọn/đánh giá container đầu vào cắt→đề xuất→execution; PP.13 đề xuất hoán cải→order hoán cải→execution; PP.14 SMRM theo MTO→MRP→execution→đăng kiểm; PP.15 đo thông số→lập hồ sơ/phương án cải tạo→order hoán cải→execution→đăng kiểm. Các sản phẩm/nhánh này là KCT design; không tạo ví dụ số lượng, batch hay costing nếu không có dữ liệu đã xác nhận.

### 14.6. PM — Asset Maintenance KCT

#### 14.6.1 Tổ chức và technical-object data

PM Blueprint mô tả Maintenance Plant là phạm vi thiết bị, khu vực giữ spare parts, thống kê/tập hợp chi phí và tổ bảo trì. Maintenance Planning Plant lập/thay đổi kế hoạch và có thể lập cho nhiều Maintenance Plant. KCT có mô hình theo đơn vị/chi nhánh và nhóm hoạt động; phải tra mã/tên chính xác trong PM Blueprint thay vì tự tạo plant mẫu.

Functional Location phân cấp khu vực theo phân xưởng; Equipment biểu diễn máy/thiết bị cá thể. Dữ liệu được nêu gồm category/type, serial/model/manufacturer, ngày đưa vào dùng, warranty, work center, Main Asset, cost center, planner group, main work center, vị trí lắp đặt, thông số kỹ thuật. Các master/reference khác: PM Work Center, Planner Group, Equipment BOM, Task List, MIC, notification, order, catalogs. BOM và task list được mô tả là xây dựng/bổ sung dần theo vòng đời equipment. PM.01 governance theo yêu cầu → kiểm tra tồn tại → sửa/tạo → thông báo requester.

#### 14.6.2 Kế hoạch, thực hiện và cost flow

- **PM.02 periodic maintenance/warranty:** xác định single-cycle, multiple-counter/cycle-set hoặc strategy → tạo maintenance plan/task list tương ứng → schedule/call plan → in kế hoạch năm và vật tư → phê duyệt trưởng phòng/kỹ thuật và ban giám đốc; nếu từ chối thì điều chỉnh. Kế hoạch thường lập năm và được điều chỉnh theo kỳ theo Blueprint. Tài liệu nêu time-based và performance/counter-based (giờ chạy/lưu lượng) cùng các kết hợp.
- **PM.03 kế hoạch định kỳ:** gọi/xem các order theo lịch → sắp xếp và trình duyệt → release → thông báo đội bảo trì → gọi MM.09 outsource hoặc MM.04/PR khi cần vật tư → issue vật tư vào order → thực hiện/ghi nhận kết quả, trạng thái và downtime → nghiệm thu quản lý → đóng order. Blueprint liệt kê IP30/IW38, ZPM05, IW32, ZMM07, MIGO, IW22/IW32.
- **PM.04 major refurbishment/capitalization:** tạo maintenance order → in và duyệt/release → gọi outsource/MM procurement nếu cần → issue vật tư và thực hiện sửa chữa lớn → cập nhật order → nghiệm thu → thu hồ sơ FI → kết thúc. Blueprint đặt mục tiêu tăng nguyên giá; xử lý capitalization và settlement cụ thể phải được đối chiếu quy trình FI-AA/CO và chính sách tài sản.
- **PM.05 internal corrective repair:** tiếp nhận và đánh giá sự cố → tạo notification/order → duyệt/release → chuẩn bị vật tư/dịch vụ → issue vật tư → sửa chữa → ghi kết quả và nhận nghiệm thu → đóng order.
- **PM.06 sold/rented assets warranty and maintenance:** lấy due calls theo plan → phê duyệt/release → tổ chức đội nội bộ/thuê ngoài và vật tư → thực hiện/ghi nhận → nghiệm thu → đóng và liên kết quy trình bán hàng khi cần.
- **PM.07 customer-owned unit repair:** bán hàng/bảo trì khảo sát → báo giá và sales order SD.14 → cập nhật phụ tùng/notification/order → duyệt/release → mua/dùng phụ tùng hoặc dịch vụ → sửa chữa, nghiệm thu → cập nhật actual vật tư/order → billing và phê duyệt xuất cổng theo thiết kế KCT.
- **PM.08 rented unit/customer-request repair:** khảo sát/báo giá/order → notification/maintenance order → duyệt/release → vật tư, dịch vụ/advance material SD.15 → sửa chữa và nghiệm thu khách hàng → issue vật tư, cập nhật/đóng order → billing.
- **PM.09 outsourced maintenance:** tạo yêu cầu mua dịch vụ gắn với order → giám đốc nhà máy duyệt → đi MM.10 procurement/service-entry/invoice → cập nhật kết quả/dịch vụ vào maintenance order.
- **PM.10 disposal/transfer:** kiểm tra và xử lý order/notification còn mở → cập nhật trạng thái equipment → đi FI-AA AA.10/luồng điều chuyển tương ứng. Không đánh dấu/xóa technical object khi chưa kiểm soát lịch sử, tài sản và chứng từ liên quan.
- **PM.11 inspection/calibration:** báo cáo thời hạn → tạo order và PR dịch vụ → duyệt order/PR → MM.10 mua dịch vụ → kiểm định/hiệu chuẩn → cập nhật kết quả, thông báo và lịch sử technical object.
- **PM.12 inter-plant repair:** mục lục PM có mã này; nội dung trong Blueprint mô tả nhánh buyer/seller giữa nhà máy, quotations/orders, repair PM.07/.08, PO, internal billing và service confirmation. Tuy nhiên mục lục chi tiết của tài liệu PM v2.0 chỉ có chương riêng đến PM.11; cần tìm/duyệt phần PM.12 đầy đủ trước khi coi là quy trình được chốt.

#### 14.6.3 PM reports trong Blueprint

Blueprint phân loại MCI5/MCI7 là báo cáo chuẩn của tài liệu; các ZPM01–ZPM11 và ZPM13 là báo cáo được đề xuất/phát triển riêng (lý lịch thiết bị, kế hoạch năm/tháng, bảo trì/sửa chữa, nghiệm thu, kiểm định, phụ tùng, chi phí, lịch sử sửa chữa, phân tích hư hỏng, tiền công). Tài liệu có chỗ nhắc ZPM12/13 nhưng danh mục báo cáo không nêu ZPM12. Không suy ra ZPM12 hoặc khả dụng của các báo cáo từ tên mã.

### 14.7. FI — Kế toán tài chính và tài sản

#### 14.7.1 FI-AA — TSCĐ/CCDC

Blueprint AA bao phủ master asset/class; capitalization; điều chỉnh nguyên giá; điều chuyển trong cùng company code hoặc liên company code; mua bán tài sản liên công ty; thuê tài chính; XDCB dở dang/mua asset/lắp đặt/chạy thử; major repair; thanh lý/tất toán CCDC/242; khấu hao/phân bổ; cuối tháng/cuối năm. Dữ liệu hệ thống được nêu: Asset Class, Chart of Depreciation, Depreciation Area, Depreciation Key, Document Type.

Các quy trình đặc thù: MM purchase có thể tạo asset/AUC/CCDC; chi phí XDCB/asset tích lũy theo Internal Order/AUC rồi settlement/capitalization; major maintenance được mô tả gắn PM order và Internal Order/asset 2413 trước khi kết chuyển sang asset hoặc CCDC; cuối kỳ đối chiếu số dư → điều chỉnh → depreciation test/run → xem chứng từ → đóng kỳ. Đây là giải pháp KCT được mô tả, không phải xác nhận tài khoản 241x hay T-code là chuẩn/còn hiệu lực. BP AA có các mã AS01/02/03, AW01N, KO88 và AFAB cùng nhiều giao dịch cổ điển; kiểm tra release và thiết kế FI-AA trước khi thao tác.

#### 14.7.2 FI-AP và FI-AR

- **AP:** hóa đơn từ PO/MM → invoice verification; hóa đơn AP trực tiếp → kiểm tra BP/supplier, xử lý down payment/security deposit nếu có, ghi invoice; vendor/customer offset nếu cùng đối tác; chuyển nợ; tạm ứng nhân viên/hoàn ứng; cuối kỳ đối chiếu, điều chỉnh, phân loại ngắn/dài hạn, in báo cáo và đóng kỳ. Blueprint nêu reconciliation account, tax code, payment terms, payment methods và các giao dịch F-47/F-48, FB60/FB65, F-44, FBL1N, OB52; đây là danh sách trong tài liệu, chưa xác nhận cho release hiện hành.
- **AR:** SD billing → khoản phải thu; có thể nhận trước, thu/hoàn tiền, cấn trừ, chuyển nợ, tính lãi quá hạn, đóng kỳ. Blueprint nêu customer check, advance receipt, billing, incoming payment, refund và clearing; lãi suất/running interest được mô tả thành test run rồi update/run thật. Các giao dịch được liệt kê gồm F-29, FB70/FB75, F-28, F-31, F-32 và FINT/OB83.
- **Month-end AP/AR:** mở kỳ mới theo kiểm soát kế toán → đối chiếu open items và phân hệ liên quan → điều chỉnh có căn cứ → phân loại nợ theo chính sách → lưu báo cáo → đóng kỳ. Không mở/đóng kỳ thay người có thẩm quyền.

#### 14.7.3 FI-CM — tiền mặt, ngân hàng và liquidity

Blueprint CM phân biệt thu tiền mặt thường với thu qua nhân viên kinh doanh; chi tiền mặt; thu/chi tài khoản ngân hàng; dự báo liquidity; thống kê dòng tiền. Chu trình thường có thông tin/đề nghị → hạch toán payment → in phiếu/ủy nhiệm chi → duyệt → thủ quỹ/ngân hàng thực hiện → cập nhật ngày/value thực tế → clearing. Liquidity forecast nhận tín hiệu từ PO/AP/payment, sales order/AR/receipt và các khoản dự báo thu chi nhập thủ công; cuối cùng chạy phân tích thanh khoản. Các mã FF63/FF7AN và một số payment T-code được Blueprint nêu, cần xác nhận hệ thống.

#### 14.7.4 FI-GL và FI-CS

- **GL:** quản trị chart of accounts/tài khoản ở các cấp được Blueprint mô tả; cập nhật tỷ giá; nhận chứng từ, kiểm tra và post bút toán tổng hợp; dùng recurring/sample documents; phân loại và sửa chứng từ sai theo trạng thái clearing; nhập bút toán lương/trích theo lương; month-end gồm đối chiếu phân hệ, điều chỉnh, ngoại tệ, GR/IR, kết chuyển, báo cáo và đóng kỳ; year-end gồm balance carryforward và adjustment period.
- **Consolidation (CS):** quản lý cấu trúc/tài khoản và dữ liệu dùng chung hợp nhất; quản lý consolidation items; thực hiện hợp nhất báo cáo tài chính. Chi tiết nguyên tắc mapping/elimination phải theo tài liệu CS và cấu hình hợp nhất, không suy ra từ FI-GL.

### 14.8. CO — Kế toán quản trị và giá thành

Blueprint CO gồm master data Cost Center, Profit Center, Internal Order, Statistical Key Figure, cost element group và các nhóm; Operating Concern, Controlling Area, Activity Type, characteristics/value fields và planning version. Quy trình điều hành: tạo/sửa/khóa master data theo yêu cầu; lập và duyệt kế hoạch chi phí phòng ban; lập kế hoạch/ngân sách Internal Order; lập kế hoạch kinh doanh theo chiều phân tích; nhập và kiểm tra statistical key figures; điều chỉnh đối tượng/chi phí; phân bổ chi phí chung; kết chuyển Internal Order theo settlement rule; ước tính giá thành; quản lý chi phí PM; tập hợp actual cost để tính giá thành thành phẩm.

Chi phí bảo trì trong Blueprint là giao điểm PM–CO: actual phát sinh được gom theo maintenance order/receiver và xử lý theo quy trình CO.10, song song với FI-AA khi sửa chữa lớn được phân loại vốn hóa. Không suy luận rằng mọi order PM tự động capitalization; receiver, settlement profile/rule và kỳ kế toán phải tra cấu hình/dữ liệu order cụ thể.

### 14.9. BI — yêu cầu phân tích nghiệp vụ

`KCT_BP_BI_v1.0.doc` yêu cầu các báo cáo: FI.01 nợ quá hạn phải thu; FI.02 nợ quá hạn phải trả; FI.03 công nợ ròng BP; FI.04 kết quả hoạt động kinh doanh; SD.01 tổng quan bán hàng; SD.02 đặt hàng/giao hàng/hóa đơn; SD.03 mức đáp ứng đơn; SD.04 tìm kiếm khách hàng; SD.05 doanh thu mới của khách cũ; MM.01 mua hàng; MM.02 nhà cung cấp; MM.03 vòng quay tồn kho; MM.04 dự trữ NVL/thành phẩm; MM.05 tồn kho; PP.01 kết quả sản xuất; PP.02 tiêu hao NVL; PP.03 thời gian sản xuất; PP.04 chi phí sản xuất; PM.01 hoạt động sửa chữa; PM.02 hoạt động bảo trì; PM.03 chi phí bảo trì/sửa chữa. Đây là mã yêu cầu/report trong Blueprint BI, không phải T-code, CDS, Fiori app hay chỉ tiêu đã có định nghĩa grain/calculation. Trước khi thiết kế báo cáo, cần thống nhất owner, công thức, nguồn, grain, thời điểm ghi nhận, đơn vị tiền/quantity, bộ lọc và reconciliation.

### 14.10. Điểm giao quy trình cần giữ nguyên khi phân tích

| Từ → đến | Mối liên hệ được Blueprint KCT nêu | Điều cần đối chiếu trước khi kết luận |
|---|---|---|
| PP/PM → MM → FI/AP | MRP hoặc maintenance requirement → PR/PO → GR/service confirmation → invoice | Account assignment, stock/non-stock, receipt, tax, GR/IR, posting period và invoice reference |
| PM → CO/FI-AA | Maintenance order actual cost; major repair có nhánh asset/AUC/241x | Order receiver, expense-vs-capital policy, settlement rule, asset class, capitalization date |
| SD → MM/PP | Gia công, hàng có sẵn từ đơn vị khác, giao hàng, hàng trả/đổi | Ownership, plant, stock status, order/delivery references và intercompany billing |
| SD → FI-AR/GL | Customer billing, installment, rental billing, returns/credit, AR adjustment | Billing relevance, tax, revenue recognition, receivable clearing và period |
| FI-CM ↔ AP/AR | Payment/receipt, advance/deposit, clearing, liquidity forecast | Bank/cash account, open item, realized payment date, clearing document và forecast category |
| PP → CO/FI/MM | Production order, material issue/receipt, actual costing | BOM/routing/version, order status, material movement, valuation, variance/WIP/settlement |

Không lấy một bước đơn lẻ khỏi chuỗi để đưa giải pháp. Khi chứng từ đã có bước downstream, xem document flow và trạng thái trước khi sửa/đảo.

### 14.11. Mâu thuẫn và kiểm tra bắt buộc trước khi dùng vận hành

1. **SAP release/edition:** BP không chốt release/deployment trong nội dung được rà soát; nhiều giao dịch kiểu SAP GUI cổ điển xuất hiện. Không xem đây là bộ T-code hiện hành cho S/4HANA hoặc Public Cloud.
2. **Customer/vendor master:** có BP ở MM/SD, nhưng FI-AP/AP-AR dùng XK03/XD03/XD01 trong một số bước. Phải làm rõ target system/CVI và giao dịch được hỗ trợ.
3. **PP version:** v2.0 và v2.1 khác master/planning data. Không hợp nhất dữ liệu hoặc suy ra dữ liệu sản xuất hiện tại từ bản cũ.
4. **PM.12:** được liệt kê trong danh mục và có các bước trong phần nội dung PM v2.0, nhưng không xuất hiện thành mục riêng trong mục lục chương 4 (mục lục dừng ở PM.11). Xác nhận document control/phê duyệt của phần PM.12 trước khi coi là quy trình được chốt.
5. **PM reports:** nơi trong tài liệu tham chiếu ZPM12/13 nhưng danh mục báo cáo nêu ZPM13, không nêu ZPM12. Cần xác nhận yêu cầu và trạng thái phát triển.
6. **MM.12:** một bước “xuất kho cho đơn hàng trả” gán MIRO. Cần đối chiếu với chủ quy trình và hệ thống; không tự thay mã trong tài liệu.
7. **CO/GL/FI legacy technical items:** một số transaction/report trong tài liệu có thể phụ thuộc release hoặc là custom (ví dụ Z*, LSMW và các mã cũ). Chỉ ghi nhận là nguồn Blueprint đã nêu; không hướng dẫn chạy khi chưa xác minh.
8. **Approval vs SAP status:** Blueprint có phê duyệt ngoài hệ thống và bước release trong SAP; chữ “đã duyệt” ngoài SAP không chứng minh chứng từ đã release, và status SAP không thay thế phê duyệt nghiệp vụ ngoài hệ thống.

### 14.12. Quy tắc áp dụng phần tổng hợp này

- Khi trả lời, trích mã Blueprint KCT và phân hệ cụ thể; không gọi mã quy trình KCT là T-code.
- Dùng Blueprint làm bằng chứng cho yêu cầu/quy trình KCT được mô tả; dùng SAP Help/Notes và hệ thống đúng release để xác nhận chức năng SAP.
- Nêu rõ bước nào từ nguồn KCT, bước nào đã xác minh độc lập ở SAP; không trộn hai lớp thành một khẳng định.
- Nếu BP không cung cấp dữ liệu, không điền bằng ví dụ chứng từ tự tạo. Nếu có mâu thuẫn ở trên, dừng phần hướng dẫn thực thi và yêu cầu bằng chứng/owner phê duyệt.
- Bản tổng hợp là tài liệu tra cứu; Blueprint gốc giữ thông tin chi tiết, sơ đồ, phụ lục, vai trò và ngoại lệ. Không được dùng bản tổng hợp để bỏ qua phê duyệt hoặc kiểm soát trong quy trình gốc.
