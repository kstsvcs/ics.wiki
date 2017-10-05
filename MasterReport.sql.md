-- individual contact info   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`individuallist`;   
CREATE TABLE  `ics`.`individuallist` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `indid` bigint(20) NOT NULL,   
  `indicsid` bigint(20) DEFAULT NULL,   
  `name` varchar(255) DEFAULT NULL,   
  `legalname` varchar(255) DEFAULT NULL,   
  `initiatedname` varchar(255) DEFAULT NULL,   
  `category` varchar(255) DEFAULT NULL,   
  `status` varchar(255) DEFAULT NULL,   
  `ashram` varchar(255) DEFAULT NULL,   
  `panno` varchar(255) DEFAULT NULL,   
  `phone` varchar(2000) DEFAULT NULL,   
  `email` varchar(2000) DEFAULT NULL,   
  `address` varchar(5000) DEFAULT NULL,   
  `dob` datetime DEFAULT NULL,   
  `dom` datetime DEFAULT NULL,   
  `familyid` bigint(20) DEFAULT NULL,   
  `familyof` varchar(255) DEFAULT NULL,   
  `counsellor` varchar(255) DEFAULT NULL,   
  `counsellorcategory` varchar(255) DEFAULT NULL,   
  `cultivator` varchar(255) DEFAULT NULL,   
  `guru` varchar(255) DEFAULT NULL,   
  numphones int default null,   
  numemails  int default null,   
  numaddresses  int default null,   
  numep int default null,   
  numer  int default null,   
   `bookstaken` bigint(20) DEFAULT NULL,   
   `booksdist` bigint(20) DEFAULT NULL,   
   `donation` bigint(20) DEFAULT NULL,   
   `collection` bigint(20) DEFAULT NULL,   
   `guruid` bigint(20) DEFAULT NULL,   
  `clorid` bigint(20) DEFAULT NULL,   
  `cultid` bigint(20) DEFAULT NULL,   
   
  PRIMARY KEY (`id`),   
  KEY `Index_indid` (`indid`),   
  KEY `Index_icsid` (`indicsid`),   
  KEY `Index_dob` (`dob`),   
  KEY `Index_dom` (`dom`),   
  KEY `Index_status` (`status`),   
  KEY `Index_category` (`category`),   
  KEY `Index_ashram` (`ashram`),   
  KEY `Index_name` (`name`),   
  KEY `Index_clor` (`counsellor`),   
  KEY `Index_cult` (`cultivator`),   
  KEY `Index_guru` (`guru`),   
  KEY `Index_clorid` (`clorid`),   
  KEY `Index_cultid` (`cultid`),   
  KEY `Index_guruid` (`guruid`)   
  ) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
/*!40000 ALTER TABLE `individuallist` DISABLE KEYS */;   
-- data population   
insert into individuallist (indid,indicsid,name,legalname,initiatedname,dob,dom,category,status,ashram,panno) select i.id,i.icsid,if(initiated_name is not null and trim(initiated_name)!='',initiated_name,legal_name) name ,legal_name,initiated_name,dob,marriage_anniversary,i.category,i.status,i.ashram,i.pan_no from individual i;   
-- phone   
-- update individuallist il, (select i.id,group_concat(concat(vc.category,":",vc.number)) number from individual i, voice_contact vc where i.id=vc.individual_id group by i.id) vct set il.phone=vct.number where il.indid=vct.id;   
update individuallist il, (select i.id,group_concat(concat(vc.number,";")) number from individual i, voice_contact vc where i.id=vc.individual_id and vc.category="CellPhone" group by i.id) vct set il.phone=vct.number where il.indid=vct.id;   
-- email   
-- update individuallist il, (select i.id,group_concat(concat(ec.category,":",ec.email_address)) email from individual i, email_contact ec where i.id=ec.individual_id group by i.id) ect set il.email=ect.email where il.indid=ect.id;   
update individuallist il, (select i.id,group_concat(concat(ec.email_address,";")) email from individual i, email_contact ec where i.id=ec.individual_id and ec.category='Personal' group by i.id) ect set il.email=ect.email where il.indid=ect.id;   
-- address   
update individuallist il, (select id,group_concat(concat(category,":",address)) address from (select i.id,a.category,group_concat(concat(a.address_line1," CITY:",c.name," STATE:",s.name," COUNTRY:",ctry.name," PIN:",ifnull(a.pincode,''))) address from individual i, address a,city c, state s,country ctry  where i.id=a.individual_id and a.city_id=c.id and a.state_id=s.id and a.country_id=ctry.id group by i.id,a.category) q group by id) qa set il.address=qa.address where il.indid=qa.id;   
-- update familyid   
update individuallist il, relationship r set il.familyid=r.individual2_id where r.status='ACTIVE' and r.relationship_group_id!=1 and il.indid=r.individual1_id;   
-- update head of family as root   
update individuallist il, (select distinct familyid from individuallist) f set il.familyid=f.familyid where il.indid=f.familyid;   
-- update family name   
update individuallist il1, individuallist il2 set il1.familyof=il2.name where il1.familyid=il2.indid;   
   
update individuallist il,(select individual_id,count(1) c from address group by individual_id) a set il.numaddresses=c where il.indid=a.individual_id;   
update individuallist il,(select individual_id,count(1) c from voice_contact group by individual_id) vc set il.numphones=c where il.indid=vc.individual_id;   
update individuallist il,(select individual_id,count(1) c from email_contact group by individual_id) ec set il.numemails=c where il.indid=ec.individual_id;   
update individuallist il,(select individual_id,count(1) c from event_participant group by individual_id) e set il.numep=c where il.indid=e.individual_id;   
update individuallist il,(select individual_id,count(1) c from event_registration group by individual_id) e set il.numer=c where il.indid=e.individual_id;   
update individuallist il,(select issued_to_id,sum(total_amount) c from challan group by issued_to_id) e set il.bookstaken=c where il.indid=e.issued_to_id;   
update individuallist il,(select issued_to_id,sum(total_amount+settle_amount) c from challan where status='SETTLED' group by issued_to_id) e set il.booksdist=c where il.indid=e.issued_to_id;   
update individuallist il,(select donated_by_id,sum(amount) c from donation group by donated_by_id) e set il.donation=c where il.indid=e.donated_by_id;   
update individuallist il,(select collected_by_id,sum(amount) c from donation group by collected_by_id) e set il.collection=c where il.indid=e.collected_by_id;   
   
   
/*!40000 ALTER TABLE `individuallist` ENABLE KEYS */;   
   
-- TODO: individual belonging to multiple families   
-- select individual1_id,count(distinct individual2_id) c from relationship r where r.status='ACTIVE' and r.relationship_group_id!=1 group by individual1_id,individual2_id order by c desc;   
   
-- CC Master   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`cclist`;   
CREATE TABLE  `ics`.`cclist` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `cleeid` bigint(20) NOT NULL,   
  `clorid` bigint(20) NOT NULL,   
  `clee` varchar(255) DEFAULT NULL,   
  `clor` varchar(255) DEFAULT NULL,   
  `clorcategory` varchar(255) DEFAULT NULL,   
  PRIMARY KEY (`id`),   
  KEY `Index_cleeid` (`cleeid`),   
  KEY `Index_clorid` (`clorid`)   
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
-- id population   
-- insert into cclist (cleeid,clorid) select distinct individual1_id cleeid,individual2_id clorid from relationship where relation_id=(select id from relation where name='Councellee of') and status='ACTIVE';   
-- clors from role   
insert into cclist (cleeid,clorid,clorcategory) select distinct individual1_id cleeid,individual2_id clorid, '' from relationship where relation_id=(select id from relation where name='Councellee of') and status='ACTIVE' and individual2_id in (select distinct individual_id from individual_role where status='VALID' and role_id in (select id from role where name in ('CongregationCounselor','BrahmachariCounselor')));   
   
-- remove non root counsellors   
-- select * from cclist where cleeid in (select distinct clorid from cclist) and cleeid!=clorid;   
-- delete from cclist where cleeid in (select * from (select distinct clorid from cclist) tmptbl) and cleeid!=clorid;   
update cclist set clorid=cleeid where cleeid in (select * from (select distinct clorid from cclist) tmptbl) and cleeid!=clorid;   
   
update cclist set clorcategory=concat('Brahmachari',',',clorcategory) where clorid in (select distinct individual_id from individual_role where status='VALID' and role_id = (select id from role where name ='BrahmachariCounselor'));   
   
update cclist set clorcategory=concat('Congregation',',',clorcategory) where clorid in (select distinct individual_id from individual_role where status='VALID' and role_id = (select id from role where name ='CongregationCounselor'));   
   
   
   
-- name population   
update cclist cl, individuallist il set cl.clee=il.name where cl.cleeid=il.indid;   
update cclist cl, individuallist il set cl.clor=il.name where cl.clorid=il.indid;   
update cclist cl, individuallist il set il.counsellor=cl.clor,il.clorid=cl.clorid,il.counsellorcategory=cl.clorcategory where cl.cleeid=il.indid;   
   
   
-- Guru Master   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`gurulist`;   
CREATE TABLE  `ics`.`gurulist` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `discipleid` bigint(20) NOT NULL,   
  `guruid` bigint(20) NOT NULL,   
  `disciple` varchar(255) DEFAULT NULL,   
  `guru` varchar(255) DEFAULT NULL,   
  PRIMARY KEY (`id`),   
  KEY `Index_discipleid` (`discipleid`),   
  KEY `Index_guruid` (`guruid`)   
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
-- id population   
insert into gurulist (discipleid,guruid) select distinct individual1_id discipleid,individual2_id guruid from relationship where relation_id=(select id from relation where name='Disciple of') and status='ACTIVE';   
   
-- name population   
update gurulist cl, individuallist il set cl.disciple=il.name where cl.discipleid=il.indid;   
update gurulist cl, individuallist il set cl.guru=il.name where cl.guruid=il.indid;   
update gurulist cl, individuallist il set il.guru=cl.guru,il.guruid=cl.guruid where cl.discipleid=il.indid;   
   
-- cult Master   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`cultlist`;   
CREATE TABLE  `ics`.`cultlist` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `indid` bigint(20) NOT NULL,   
  `cultid` bigint(20) NOT NULL,   
  `individual` varchar(255) DEFAULT NULL,   
  `cult` varchar(255) DEFAULT NULL,   
  PRIMARY KEY (`id`),   
  KEY `Index_indid` (`indid`),   
  KEY `Index_cultid` (`cultid`)   
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
-- id population   
insert into cultlist (indid,cultid) select distinct individual1_id indid,individual2_id cultid from relationship where relation_id=(select id from relation where name='Cultivated by') and status='ACTIVE';   
   
-- name population   
update cultlist cl, individuallist il set cl.individual=il.name where cl.indid=il.indid;   
update cultlist cl, individuallist il set cl.cult=il.name where cl.cultid=il.indid;   
update cultlist cl, individuallist il set il.cultivator=cl.cult,il.cultid=cl.cultid where cl.indid=il.indid;   
   
-- PC Master   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`pclist`;   
CREATE TABLE  `ics`.`pclist` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `pcid` bigint(20) NOT NULL,   
  `pcheadid` bigint(20) DEFAULT NULL,   
  `pc` varchar(255) DEFAULT NULL,   
  `pchead` varchar(255) DEFAULT NULL,   
  PRIMARY KEY (`id`),   
  KEY `Index_pcid` (`pcid`),   
  KEY `Index_pcheadid` (`pcheadid`),   
  KEY `Index_pc` (`pc`),   
  KEY `Index_pchead` (`pchead`)   
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
-- list of all pc members   
insert into pclist (pcid) select distinct individual_id from individual_role ir,role r where ir.status='VALID' and ir.role_id=r.id and r.name like 'PatronCare%';   
-- insert pc head id, if exists   
update pclist p, relationship r set p.pcheadid=r.individual2_id where r.relation_id=(select id from relation where name='Sevak of') and status='ACTIVE' and r.individual1_id=p.pcid;   
-- update names   
update pclist p,individual i set p.pc=if(initiated_name is not null and trim(initiated_name)!='',initiated_name,legal_name) where p.pcid=i.id;   
update pclist p,individual i set p.pchead=if(initiated_name is not null and trim(initiated_name)!='',initiated_name,legal_name) where p.pcheadid=i.id;   
   
-- update counsellor of family members   
-- update individuallist mem,individuallist head  set mem.counsellor=head.counsellor where mem.familyid=head.indid and mem.familyid is not null and mem.counsellor is null;   
   
-- CC Report   
-- table definiton   
DROP TABLE IF EXISTS `ics`.`ccreport`;   
CREATE TABLE  `ics`.`ccreport` (   
  `id` bigint(20) NOT NULL AUTO_INCREMENT,   
  `costcategory` varchar(255) DEFAULT NULL,   
  `costcenter` varchar(255) DEFAULT NULL,   
  `scheme` varchar(255) DEFAULT NULL,   
  `collector` varchar(255) DEFAULT NULL,   
  `collectorsCounsellor` varchar(255) DEFAULT NULL,   
  `collectorsCounsellorCategory` varchar(255) DEFAULT NULL,   
  `donor` varchar(255) DEFAULT NULL,   
  `donorsCounsellor` varchar(255) DEFAULT NULL,   
  `donorsCounsellorCategory` varchar(255) DEFAULT NULL,   
  `donorsFamily` varchar(255) DEFAULT NULL,   
  `amount` decimal(19,2) DEFAULT NULL,   
  `pc` varchar(255) DEFAULT NULL,   
  `pchead` varchar(255) DEFAULT NULL,   
  `counsellorCategory` varchar(255) DEFAULT NULL,   
  `counsellor` varchar(255) DEFAULT NULL,   
  `counsellee` varchar(255) DEFAULT NULL,   
  `donation` decimal(19,2) DEFAULT NULL,   
  `collection` decimal(19,2) DEFAULT NULL,   
  `contribution` decimal(19,2) DEFAULT NULL,   
  `donorid` bigint(20) DEFAULT NULL,   
  `donorclorid` bigint(20) DEFAULT NULL,   
  `collectorid` bigint(20) DEFAULT NULL,   
  `collectorclorid` bigint(20) DEFAULT NULL,   
  `cloricsid` bigint(20) DEFAULT NULL,   
  `cleeicsid` bigint(20) DEFAULT NULL,   
  `clor_phone` varchar(255) DEFAULT NULL,   
  `clor_email` varchar(255) DEFAULT NULL,   
  `clee_phone` varchar(255) DEFAULT NULL,   
  `clee_email` varchar(255) DEFAULT NULL,   
  `donor_panno` varchar(255) DEFAULT NULL,   
  `donor_phone` varchar(2000) DEFAULT NULL,   
  `donor_email` varchar(2000) DEFAULT NULL,   
  `donor_address` varchar(5000) DEFAULT NULL,   
  `donor_legalName` varchar(255) DEFAULT NULL,   
  PRIMARY KEY (`id`),   
  KEY `Index_counsellor` (`counsellor`),   
  KEY `Index_counsellee` (`counsellee`),   
  KEY `Index_cloricsid` (`cloricsid`),   
  KEY `Index_cleeicsid` (`cleeicsid`)   
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;   
   
-- for a given period   
-- insert into ccreport (costcategory,costcenter,scheme,collector,collectorsCounsellor,collectorsCounsellorCategory,donor,donorsCounsellor,donorsCounsellorCategory,donorsFamily,amount,pc,pchead) select ad.*,p.pc, p.pchead from (select ccat.name costcategory, cc.name costcenter, s.name scheme, ilcoll.name collector, ilcoll.counsellor collectorsCounsellor, ilcoll.counsellorcategory collectorsCounsellorCategory, ildonor.name donor, ildonor.counsellor donorsCounsellor, ildonor.counsellorcategory donorsCounsellorCategory,ildonor.familyof donorsFamily, sum(amount) amount from donation d, scheme s, cost_center cc, cost_category ccat, individuallist ildonor, individuallist ilcoll  where d.scheme_id=s.id and s.cc_id=cc.id and cc.cost_category_id=ccat.id and d.donated_by_id=ildonor.indid and d.collected_by_id=ilcoll.indid and fund_receipt_date>='2015-04-01 00:00:00' and fund_receipt_date<'2016-04-01 00:00:00' group by s.name,collected_by_id,donated_by_id) ad left join pclist p on ad.collector=p.pc and ad.donorsCounsellor is null;   
   
-- update ccreport set counsellorCategory=donorsCounsellorCategory,counsellor=donorsCounsellor,counsellee=donor,donation=amount where donorsCounsellor is not null;   
-- update ccreport set counsellorCategory=collectorsCounsellorCategory,counsellor=collectorsCounsellor,counsellee=collector,collection=amount where donorsCounsellor is null;   
-- update ccreport set contribution=ifnull(donation,0)+ifnull(collection,0);   
