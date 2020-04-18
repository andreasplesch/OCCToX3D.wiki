```
Delivered-To: andreasplesch@gmail.com
Received: by 2002:a54:2482:0:0:0:0:0 with SMTP id m2csp1156528eco;
        Sat, 18 Apr 2020 10:27:34 -0700 (PDT)
X-Google-Smtp-Source: APiQypJPhqKRCiPLmVkobhbviy+vwKLDF/b/m9E1NNwDQcaRFc/dlZ2vjvMUpadLvXPH1dFWFXTC
X-Received: by 2002:a17:902:6bc8:: with SMTP id m8mr9139925plt.104.1587230854226;
        Sat, 18 Apr 2020 10:27:34 -0700 (PDT)
Return-Path: <brutzman@nps.edu>
Received: from mule.nps.edu (mule.nps.edu. [205.155.65.106])
        by mx.google.com with ESMTP id y3si19892096pgj.434.2020.04.18.10.27.33
        for <andreasplesch@gmail.com>;
        Sat, 18 Apr 2020 10:27:34 -0700 (PDT)
Received-SPF: pass (google.com: domain of brutzman@nps.edu designates 205.155.65.106 as permitted sender) client-ip=205.155.65.106;
Authentication-Results: mx.google.com;
       arc=fail (signature failed);
       spf=pass (google.com: domain of brutzman@nps.edu designates 205.155.65.106 as permitted sender) smtp.mailfrom=brutzman@nps.edu;
       dmarc=pass (p=NONE sp=NONE dis=NONE) header.from=nps.edu
X-ASG-Debug-ID: 1587230827-0e394549633b38d0001-2NTtQT
Received: from mail.nps.edu (synergos.ern.nps.edu [172.20.4.116]) by mule.nps.edu with ESMTP id YjroajlYCw2b0RbK; Sat, 18 Apr 2020 10:27:07 -0700 (PDT)
X-Barracuda-Envelope-From: brutzman@nps.edu
Received: from skywalker.ern.nps.edu (172.20.4.117) by synergos.ern.nps.edu (172.20.4.116) with Microsoft SMTP Server (version=TLS1_2, cipher=TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384_P256) id 15.1.1531.3; Sat, 18 Apr 2020 10:27:06 -0700
Received: from NAM10-BN7-obe.outbound.protection.outlook.com (104.47.70.101) by skywalker.ern.nps.edu (172.20.4.117) with Microsoft SMTP Server (version=TLS1_2, cipher=TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384_P256) id 15.1.1531.3 via Frontend Transport; Sat, 18 Apr 2020 10:27:06 -0700
ARC-Seal: i=1; a=rsa-sha256; s=arcselector9901; d=microsoft.com; cv=none; b=Oj105x8wJoBFSypXO6N3U37JWJEbNhwq/WqyXBx+dy9O0Gu5KEhOBcxW0I5PLJbA/WcUzcVgpK+TQKHe3uGwKlFpXPnkNz6tYTkYhbWllfDbKoHO+kGsrPbp/elFh+boMFyfpwl/rqispf958mCUtFRyTfyck/TdjseV/gsoB2V9Guz29x+xQTM/HgFes3xSTHQWK2spoM6aKV5r/wtGYRmAC8tnnxBFBF6Nu+PyygtVXWscI8xAEL8gecatmVxWF/FXiWoVJBEq7dMlT1lHjGkEAUMVc+OT3Mp93I4nuMADatfUSXxQCQwDSq1hnyptBiH7Igzrupj6n0u9GEcyEw==
ARC-Message-Signature: i=1; a=rsa-sha256; c=relaxed/relaxed; d=microsoft.com; s=arcselector9901; h=From:Date:Subject:Message-ID:Content-Type:MIME-Version:X-MS-Exchange-SenderADCheck; bh=ZxkqgNcX2zcUsPl5zUmtHAJK4wQBCAcxsom6aqTyMNE=; b=m8Uz07xV/k9iRkvE2BlNqSSAGSwJPZox6MG8PPbD4PJUDEpO0PwvPsEcdDX6rEyAPVykjqrPyPlwKHub3CsroPFwFH/kj9MkdxhoMqcPZ40Vy7dvZiW+LEgGlEPQNGBxcW8zDSBbxawmovNFTXiqrVHhtdHeYlN2PFLcc/1jrlyTQKJ5oehV6/GURNOFPVFJi1Kw7v2n5wdTLk80mtaQEWWOzMIW1wAWc+hIZdh03FN0s86G0Ilur2uBb8ovxN3FBmyON7CPCCwxTGrFCT76ft9Nwwn6RaLgh/FwlEONHgxpf5lRsGRT05W0g6lcU35Kqp8ZrHu+IJbVG8UD/sRN+g==
ARC-Authentication-Results: i=1; mx.microsoft.com 1; spf=pass smtp.mailfrom=nps.edu; dmarc=pass action=none header.from=nps.edu; dkim=pass header.d=nps.edu; arc=none
Authentication-Results: spf=none (sender IP is ) smtp.mailfrom=brutzman@nps.edu;
Received: from BY5PR13MB3346.namprd13.prod.outlook.com (2603:10b6:a03:1a9::15) by BY5PR13MB3428.namprd13.prod.outlook.com (2603:10b6:a03:1ae::28) with Microsoft SMTP Server (version=TLS1_2, cipher=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384) id 15.20.2937.6; Sat, 18 Apr 2020 17:27:05 +0000
Received: from BY5PR13MB3346.namprd13.prod.outlook.com ([fe80::dd31:b21b:f5c5:a027]) by BY5PR13MB3346.namprd13.prod.outlook.com ([fe80::dd31:b21b:f5c5:a027%7]) with mapi id 15.20.2937.011; Sat, 18 Apr 2020 17:27:05 +0000
X-Barracuda-Effective-Source-IP: UNKNOWN[2603:10b6:a03:1ae::28]
X-Barracuda-Apparent-Source-IP: 2603:10b6:a03:1ae::28
Subject: Re: [x3d-public] file converter based on pythonocc
To: Andreas Plesch <andreasplesch@gmail.com>
X-ASG-Orig-Subj: Re: [x3d-public] file converter based on pythonocc
References: <CAKdk67uNdFZogOGetQTGFyRV4_NAaWF-zSdC--i3sBoqMa0yAg@mail.gmail.com>
From: Don Brutzman <brutzman@nps.edu>
Organization: Naval Postgraduate School (NPS)
CC: X3D Graphics public mailing list <x3d-public@web3d.org>
Message-ID: <197aa6e1-e95b-4e13-db14-e53dba5b688a@nps.edu>
Date: Sat, 18 Apr 2020 10:27:02 -0700
User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; rv:68.0) Gecko/20100101 Thunderbird/68.7.0
In-Reply-To: <CAKdk67uNdFZogOGetQTGFyRV4_NAaWF-zSdC--i3sBoqMa0yAg@mail.gmail.com>
Content-Type: text/plain; charset="utf-8"; format=flowed
Content-Language: en-US
Content-Transfer-Encoding: 7bit
X-ClientProxiedBy: BYAPR02CA0043.namprd02.prod.outlook.com (2603:10b6:a03:54::20) To BY5PR13MB3346.namprd13.prod.outlook.com (2603:10b6:a03:1a9::15)
MIME-Version: 1.0
X-MS-Exchange-MessageSentRepresentingType: 1
Received: from [172.20.221.131] (205.155.65.226) by BYAPR02CA0043.namprd02.prod.outlook.com (2603:10b6:a03:54::20) with Microsoft SMTP Server (version=TLS1_2, cipher=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384) id 15.20.2921.25 via Frontend Transport; Sat, 18 Apr 2020 17:27:04 +0000
X-Originating-IP: [205.155.65.226]
X-MS-PublicTrafficType: Email
X-MS-Office365-Filtering-Correlation-Id: f83a4764-2947-4460-ed8f-08d7e3bdb691
X-MS-TrafficTypeDiagnostic: BY5PR13MB3428:
X-MS-Exchange-Transport-Forked: True
X-Microsoft-Antispam-PRVS: <BY5PR13MB3428554FBFBFF817D107E82AC4D60@BY5PR13MB3428.namprd13.prod.outlook.com>
X-MS-Oob-TLC-OOBClassifiers: OLM:8882;
X-Forefront-PRVS: 0377802854
X-Forefront-Antispam-Report: CIP:255.255.255.255;CTRY:;LANG:en;SCL:1;SRV:;IPV:NLI;SFV:NSPM;H:BY5PR13MB3346.namprd13.prod.outlook.com;PTR:;CAT:NONE;SFTY:;SFS:(4636009)(376002)(346002)(39850400004)(136003)(366004)(396003)(2906002)(186003)(16526019)(31696002)(4326008)(5660300002)(31686004)(26005)(8936002)(86362001)(81156014)(8676002)(53546011)(52116002)(66556008)(966005)(2616005)(956004)(6916009)(36756003)(36916002)(75432002)(6486002)(316002)(66476007)(786003)(478600001)(66946007)(16576012);DIR:OUT;SFP:1101;
Received-SPF: None (protection.outlook.com: nps.edu does not designate permitted sender hosts)
X-MS-Exchange-SenderADCheck: 1
X-Microsoft-Antispam: BCL:0;
X-Microsoft-Antispam-Message-Info: SeOGuS2duKf7Lbsapdm7GTvj0Wa/WNnoQ/ScfKMJV4dElBHMb8cTjW1ExxfXYzc4ATDtG1S5TwcTiyhw3E2Npp/I7fVlpzY+TnBkOPcqbi+VlPBDVn5c7TkVmOflc8KfSwMXwfik1upPb2AM6esPjwTrshZstg0cF0fTnVXFGhDw8h9dB0OZn6qGDTWgPQ9ARwNq8mdBlNB+1FXxhGVFJKTxeVGH8TjjF3s3chd945WkJ4mUPn3i8Ah4yk/TncsTvk/clbk1cVsNAi0/pYSaV+bsq4pKAQDmwkLxXWt11c4aZHP3brjW6VxOPNBRXxT9dTec52tpoG3d07MHguh0scnb5d6E//uCsYsrsSPSt6ptdwSRnoe4/zPg8W8ZonadYiA5PzZKkzYJpmDVVmsSiTOrER2PuHwQ1hF4Ol9nMnjIwPrKF6OCjXQWTqMPmO9p/K2kkESbwfstM71x6x74WxI3RSzT454tU/nVwL8Y3RCkFM6fKLtuF8hx+UgQ1zP5DVyeb+URX2RR7jKr/58Qfg==
X-MS-Exchange-AntiSpam-MessageData: jMFsJuOy+AO9tFklsaBxxT2q5vbCxMUlAu8l6wzMUmvHrm+RVSIfRcfEgkUTlAN1iZmDJrLUPPLjJ/kfvTrDQVOvfv+KPqhQ7s+5im3RV62/fyRgu4bgeKIA6a7gjRnGhFwhjjEmioVthHdONuGCig==
X-MS-Exchange-CrossTenant-Network-Message-Id: f83a4764-2947-4460-ed8f-08d7e3bdb691
X-MS-Exchange-CrossTenant-OriginalArrivalTime: 18 Apr 2020 17:27:05.3302 (UTC)
X-MS-Exchange-CrossTenant-FromEntityHeader: Hosted
X-MS-Exchange-CrossTenant-Id: 6d936231-a517-40ea-9199-f7578963378e
X-MS-Exchange-CrossTenant-MailboxType: HOSTED
X-MS-Exchange-CrossTenant-UserPrincipalName: huOjWuXDr398G2o/aF4CbxiCVUGnfXMadm6+5ErOVcSLgaH6LU+JCXwmlVH15gdISHihWXwrVFLrzEoRwRZxdA==
X-MS-Exchange-Transport-CrossTenantHeadersStamped: BY5PR13MB3428
X-OriginatorOrg: nps.edu
X-Barracuda-Connect: synergos.ern.nps.edu[172.20.4.116]
X-Barracuda-Start-Time: 1587230827
X-Barracuda-URL: https://205.155.65.106:443/cgi-mod/mark.cgi
X-Virus-Scanned: by bsmtpd at nps.edu
X-Barracuda-Scan-Msg-Size: 3116
X-Barracuda-BRTS-Status: 1
X-Barracuda-Spam-Score: 1.50
X-Barracuda-Spam-Status: No, SCORE=1.50 using global scores of TAG_LEVEL=1000.0 QUARANTINE_LEVEL=1000.0 KILL_LEVEL=9.0 tests=MSGID_FROM_MTA_HEADER, MSGID_FROM_MTA_HEADER_2
X-Barracuda-Spam-Report: Code version 3.2, rules version 3.2.3.81263 Rule breakdown below
	 pts rule name
              description ---- ---------------------- -------------------------------------------------- 0.00 MSGID_FROM_MTA_HEADER
  Message-Id was added by a relay 1.50 MSGID_FROM_MTA_HEADER_2 Message-Id was added by a relay

Hi Andreas, sounds like a great idea to me.  Here are some peripheral points of support.

Last weekend i updated and deployed the x3d.py package (sometimes called X3DPSAIL) at

[1]	Python Package Index (PyPi) x3d 0.0.25
	Package support for Extensible 3D (X3D) Graphics International Standard (IS)
	https://pypi.org/project/x3d/

[2]	Python X3D Package x3d.py,X3D Python Scene Access Interface Library (X3DPSAIL)
	https://www.web3d.org/x3d/stylesheets/python/python.html

"The x3d.py Python X3D Package supports programmers with Python interfaces and objects for standards-based X3D programming, all as open source.
The presentation *Python X3D Package Implementation* provides an overview and shows examples."

[2.1]	Python X3D Package Implementation
	https://www.web3d.org/x3d/stylesheets/python/documents/PythonX3dPackageImplementation.pdf

So you would use this library for model creation and data-driven improvement, no need to reinvent X3D data structures or methods.

This is autogenerated from X3DUOM so it will always stay in sync with latest/greatest X3D4.

We've done some preliminary work with Jupyter notebook, listed there.  Lots of potential projects in TODO section.

[2.2]	X3DPSAIL: Jupyter notebook, TODO
	https://www.web3d.org/x3d/stylesheets/python/python.html#Jupyter
	https://www.web3d.org/x3d/stylesheets/python/python.html#TODO

For pythonocc conversion efforts, will be happy to ensure that
a. all improvements to API are applied,
b. ensure that validation of all scene-graph inputs remains rigorous,
b. utility methods are added for easy use together,
d. examplar conversion models are properly saved in X3D Examples Archive,
e. Whatever else!

Looks like there is vast potential here.  Hoping folks start picking it up and applying capabilities.

Have fun with X3D Python!  8)


On 4/17/2020 5:15 PM, Andreas Plesch wrote:
> Did somebody put together an x3d converter based on pythonocc ?
> 
> Here is an example:
> 
> https://senties-martinelli.com/software/cad-viewer
> 
> It could convert  step, stp, igs, iges, obj and stl formats. Format
> import and export is only a small subset of pythonocc
> (https://github.com/tpaviot/pythonocc-core) but I think just making
> this functionality easy to use with a dedicated converter could be
> really valuable.
> 
> In the end, I think a  web service just for conversion would be most useful.
> 
> I played with the Jupyter notebook and could generate with only a few lines x3d.
> 
> And there are ways to generate a standalone webapp from a notebook:
> https://discourse.jupyter.org/t/how-to-transform-a-jupyter-notebook-into-a-webapp/758/6
> 
> That could be quick way to offer a web service.
> 
> Have there been attempts of this kind ? Would there be interest in a
> open source github hosted project ?
> 
> -Andreas

all the best, Don
-- 
Don Brutzman  Naval Postgraduate School, Code USW/Br       brutzman@nps.edu
Watkins 270,  MOVES Institute, Monterey CA 93943-5000 USA   +1.831.656.2149
X3D graphics, virtual worlds, navy robotics http://faculty.nps.edu/brutzman
```