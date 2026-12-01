---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-01"

keywords: example, isolated plan, connect to service instance, create service instance, service credentials, instance, IBM Cloudant, cloudant

subcollection: cloudant-gen2

content-type: tutorial
services: Cloudant
account-plan: paid
completion-time: 20m

---

{{site.data.keyword.attribute-definition-list}}

# Getting started with the {{site.data.keyword.cloudant_short_notm}} Isolated plan
{: #getting-started-with-cloudant-isolated-plan}
{: toc-content-type="tutorial"}
{: toc-services="Cloudant"}
{: toc-completion-time="20m"}

Create an {{site.data.keyword.cloudant_short_notm}} Isolated plan service instance from the {{site.data.keyword.cloud_notm}} dashboard and scale its capacity by following this step-by-step tutorial.
{: shortdesc}

The {{site.data.keyword.cloudantfull}} Getting started with the Isolated Plan tutorial demonstrates how to use the {{site.data.keyword.cloud}} dashboard to create an {{site.data.keyword.cloudant_short_notm}} Isolated service instance and obtain service credentials to connect to it. Finally, you will use the {{site.data.keyword.cloudant_short_notm}} database using the Dashboard.

If you'd prefer to create a {{site.data.keyword.cloudant_short_notm}} instance using the command line, see the [Creating a service instance using the IBM Cloud CLI](/docs/cloudant-gen2?topic=cloudant-gen2-creating-an-ibm-cloudant-instance-on-ibm-cloud-by-using-the-ibm-cloud-cli) tutorial.
{: tip}

## Objectives
{: #objectives-get-started}

- Create an {{site.data.keyword.cloudant_short_notm}} Isolated plan service instance.
- Scale the instance to add the capacity to deal with a higher volume of API calls per second.

## Creating an Isolated plan service instance
{: #creating-an-ibm-cloudant-isolated-plan-service-instance}
{: step}

1.  Log in to your {{site.data.keyword.cloud_notm}} account, and click **Create resource**.

    ![{{site.data.keyword.cloud_notm}} Dashboard, which includes Build tile, Monitor your resources tile, Create and deploy an application tile, API Connect tile, Integrate Watson with anything tile, and Watson starter kits tile. ](images/img0001.png){: caption="{{site.data.keyword.cloud_notm}} Dashboard" caption-side="bottom"}

    The {{site.data.keyword.cloud_notm}} Dashboard can be found at the [{{site.data.keyword.cloud_notm}} Dashboard](https://cloud.ibm.com/){: external}.
    After you authenticate with your username and password,
    you're presented with the {{site.data.keyword.cloud_notm}} Dashboard.
    {: note}

2.  Type `Cloudant` in the Search bar and click to open it.

3.  Select an offering and an environment.

4.  Type an instance name.

    ![Create the {{site.data.keyword.cloudant_short_notm}} service name and credentials.](images/img_isolated001.png){: caption="{{site.data.keyword.cloudant_short_notm}} Isolated plan service name and credentials" caption-side="bottom"}


    Verify that the resource group is correct. Add a tag if you like.
    {: note}
    In this example, the instance name is `Cloudant-rd`.

5.  Choose the Isolated Gen 2 plan.

6.  To create the service, click **Create**.

    After you click **Create**, the system displays a message to say that the instance is being provisioned, which returns you to the Resource list. From the Resource list, you see that the status for your instance is, **Provision in progress**.

7.  After you create an instance, the status changes to **In Progess**, and then to **Active** when it's ready to use. It may take up to an hour for an instance to reach **Active** state - monitor the {{site.data.keyword.cloud_notm}} Dashboard's resource list to check on the provisioning status.

8.  Click the instance, and proceed to the next section, [Scaling the instance](#scaling-the-instance).

## Scaling the instance
{: #scaling-the-instance}
{: step}

1. Click on the **Capacity** to show the instance's current provisioned throughput capacity.

    ![{{site.data.keyword.cloud_notm}} Dashboard, showing the current provisioned capacity of our {{site.data.keyword.cloudant_short_notm}} Isolated instance ](images/img_isolated004.png){: caption="{{site.data.keyword.cloud_notm}} Dashboard - {{site.data.keyword.cloudant_short_notm}} Isolated instance" caption-side="bottom"}

2. Click the **Upgrade Capacity** link to show the current and target capacity. Choose a new **Capacity** value from the pull-down list. {{site.data.keyword.cloudant_short_notm}} Isolated plans allow capacity values of `40`, `60`, `80` or `100` blocks, where each block represents 100 reads, 50 writes and 5 queries per second.

    ![{{site.data.keyword.cloud_notm}} Dashboard, showing current and target capacity of a {{site.data.keyword.cloudant_short_notm}} Isolated instance ](images/img_isolated002.png){: caption="{{site.data.keyword.cloud_notm}} Dashboard - {{site.data.keyword.cloudant_short_notm}} Isolated instance" caption-side="bottom"}

3. Click the **Apply Changes* button.

    ![{{site.data.keyword.cloud_notm}} Dashboard, showing how to upgrade the capacity of a {{site.data.keyword.cloudant_short_notm}} Isolated instance ](images/img_isolated003.png){: caption="{{site.data.keyword.cloud_notm}} Dashboard - apply capacity upgrade of {{site.data.keyword.cloudant_short_notm}} Isolated instance" caption-side="bottom"}

4. It may take up to an hour for capacity changes to have an effect. Monitor the {{site.data.keyword.cloud_notm}} Dashboard's resource list.
