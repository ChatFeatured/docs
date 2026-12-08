# Webflow

> Publish ChatFeatured articles to a Webflow CMS collection as drafts, live items or on a schedule.

The Webflow integration creates items in one CMS collection on your Webflow site. You'll find it under **Integrations → Webflow**. Connect it by approving the ChatFeatured app in Webflow or with a site API token, pick the collection, then publish each article from its page in ChatFeatured.

## Prepare your collection

ChatFeatured reads your collection's fields when you connect, so set the collection up first.

**Required.** Save & Connect stays disabled until these three are mapped:

| ChatFeatured value | Webflow field type | Default pick |
| - | - | - |
| Title | Plain text | The built-in **Name** field |
| Slug | Slug | The built-in **Slug** field |
| Body | Rich text | The first Rich text field |

**Optional, matched by field slug.** ChatFeatured fills these if it finds a field of the right type whose slug (shown in the field's settings in Webflow) matches:

| ChatFeatured value | Webflow field type | Field slug |
| - | - | - |
| Excerpt | Plain text | `excerpt` or `summary` |
| Meta description | Plain text | `meta-description` or `seo-description` |
| Featured image | Image | Any slug containing `feature`, `hero`, `thumbnail` or `cover`, or `main-image` / `post-image` |
| Author | Reference or Plain text | Any slug containing `author` |
| Publish date | Date/Time | The first Date/Time field |

**Everything else is set per article.** Once you're connected, every field in the collection is listed under **Fields** on the integration page. A field ChatFeatured didn't match shows **Set per article**: it appears on every article under **Additional Metadata**, where you fill in its value, and the default you give it on the Fields card is used when an article leaves it empty. Most Webflow field types are supported (text, rich text, image, date, link, color, switch, number, option, reference and multi-reference). For Reference and Multi-reference fields, such as Tags, the items must already exist in the referenced collection; ChatFeatured matches them by name.

Fields that are required in Webflow are required here too. While one is empty, the publish button is disabled and its tooltip lists the missing fields.

To change where a field gets its value, pick another option under **Value comes from**: one of the article's own fields, such as **Excerpt**, or **Set per article**. If no field takes the title, slug or body, the card warns you, for example "Webflow needs a field for the title".

If you add or remove fields in Webflow later, click **Sync fields from Webflow** on the Fields card. Fields are named in Webflow, so you add, rename and remove them there.

## Connect Webflow

There are two ways to connect. Use the ChatFeatured app if **Integrations → Webflow** shows a **Connect Webflow** button, or if you're installing ChatFeatured from the Webflow Marketplace. Otherwise use a site API token.

### With the ChatFeatured app

**1. Start the connection**

In ChatFeatured, open **Integrations → Webflow** and click **Connect Webflow**. If you installed ChatFeatured from the Webflow Marketplace instead, you start on Webflow's screen and skip to the next step.

**2. Approve the app in Webflow**

Webflow lists what the app can do: read your site and CMS data, and edit CMS data. Tick the sites ChatFeatured may publish to and click **Authorize App**. You need to be signed in to Webflow as someone who can authorize apps on that site.

**3. Pick the site and collection**

Back in ChatFeatured, choose the site under **Select Site**, then the collection under **Select CMS Collection**. If you started in Webflow and have more than one project, you're asked which project to connect first.

**4. Map the required fields**

Under **Map Fields**, check **Title Field**, **Slug Field** and **Body Field**, then click **Save & Connect**.

Finish within an hour of approving the app. After that the approval expires and you start again.

Clicking **Disconnect** also removes the app's access to your site in Webflow. If you remove the app in Webflow instead (under **Apps & Integrations** in your Webflow settings), the connection here turns inactive and you connect again to keep publishing.

### With a site API token

**1. Create a site API token in Webflow**

In Webflow, open the site's settings, go to **Apps & Integrations**, and scroll to **API access**. Click **Generate API token**, give the token a name such as "ChatFeatured", and set two permissions, leaving the rest at **No access**:

* **CMS**: Read and write
* **Sites**: Read-only

Click **Generate token** and copy it; Webflow shows it only once. Only site administrators can create tokens, and Webflow expires a token that goes unused for a year.

**2. Test the token**

In ChatFeatured, open **Integrations → Webflow**, paste the token into **Webflow API Token**, and click **Test Connection**. If the page shows **Connect Webflow**, click **Use an API token instead** first.

**3. Pick the site and collection**

Choose the site under **Select Site**, then the collection under **Select CMS Collection**.

**4. Map the required fields**

Under **Map Fields**, check **Title Field**, **Slug Field** and **Body Field**, then click **Save & Connect**.

To switch to a different collection or site, disconnect and connect again. Disconnecting deletes the connection's fields and the values you entered for them on articles. Items already in Webflow stay.

## Publish an article

Open the article and click the publish button (**Publish to Webflow** if you have more than one destination). In the dialog, pick a **Publish Status**:

* **Save as Draft** creates the item in Webflow as a draft. Tick **Mark as published in ChatFeatured** if you also want the article marked Published here.
* **Publish Now** publishes the item to your live site straight away.
* **Schedule** publishes it at the date, time and timezone you pick. You get an email when it goes live, or with the error if it fails.

The **Author** box appears when your collection has an author field. The featured image is sent by URL, so it must be publicly reachable.

| Action | In Webflow | Article in ChatFeatured |
| - | - | - |
| Save as Draft | Draft created, or the existing one updated | Keeps its current status unless you ticked **Mark as published** |
| Publish Now | Created or updated, then live | Published |
| Schedule | Created and published at the scheduled time | Scheduled, then Published |
| Reschedule | The one scheduled publish moves to the new time | Stays Scheduled |
| Cancel Schedule | The scheduled publish is cancelled | Back to Review |
| Unpublish | The item goes back to a draft, off your live site | Back to Review |
| Publish again | The same item is updated | Published |

Deleting an article in ChatFeatured doesn't touch the Webflow item.

To change a published article, choose **Unpublish** from its menu in the Articles list, edit it, then publish again. The same Webflow item is updated.

Tables go into your Rich text field as custom code embeds, since Webflow's rich text has no table of its own. They're styled with borders and a shaded header row, and on a narrow screen a wide table scrolls sideways. In Webflow's editor each table shows as a box saying "This embed will only appear on the published/exported site". You can edit the text around it there, but to change a table, edit it in ChatFeatured and publish again. If a table on your site has no borders, or shows in Webflow's editor as one line per cell, publish the article again to fix it.

ChatFeatured doesn't send an SEO title. Bind your collection template's SEO title and meta description to Name and your meta description field in Webflow's page settings.

## Troubleshooting

The latest publishing error also shows on the Webflow integration page as "Last error".

> [accordion] … is N characters; Webflow allows at most N
>
> The text is longer than the field's limit in Webflow. Shorten it in ChatFeatured, or raise the limit on the field in Webflow.

> [accordion] Validation Error: …
>
> Webflow rejected the item, and the message names the field. Often it's a required field ChatFeatured doesn't fill, such as a required excerpt on an article with no excerpt. Fix the field, then publish again.

> [accordion] ChatFeatured no longer has access to this Webflow site
>
> The ChatFeatured app was removed from the site in Webflow, so its access ended. Open **Integrations → Webflow** and click **Connect Webflow** to approve it again. Your field settings are kept when you pick the same collection.

> [accordion] Your Webflow authorization expired
>
> More than an hour passed between approving the app in Webflow and finishing setup. Click **Connect Webflow** and approve it again.

> [accordion] The connection test fails
>
> Check that you copied the whole token, that it comes from the site you want to publish to, and that its permissions give **CMS** Read and write and **Sites** Read-only.

## Related

* [Articles](../using-chatfeatured/articles.md): the article lifecycle and the Content Calendar
* [Framer](./framer-integration.md): a plugin-based alternative


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.

---

This page mirrors [docs.chatfeatured.com/integrations/webflow](https://docs.chatfeatured.com/integrations/webflow).
