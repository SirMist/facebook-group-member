[Facebook Group Member](https://apify.com/mdgjtp1/facebook-group-member?fpr=data)

# 👥 Facebook Group Member Scraper

## 🚀 Introduction

### 🔍 Extract member information from any public Facebook group

Facebook Group Member Scraper is an Apify Actor that helps you collect member lists from public Facebook groups. This Actor allows you to easily retrieve information about group members without having to write complex code or handle Facebook authentication yourself.

## ✨ Features

- 🔍 Collect detailed information about Facebook group members
- 🔄 Support for retrieving information about thousands of members
- 👑 Identify administrators and moderators in the group
- 📅 Store information about when members joined the group
- 🔗 Extract profile URLs for each member
- 📊 Data is stored in a structured format, easy to analyze

## 📋 How to Use

### Input Parameters

| Parameter | Description | Required |
| --- | --- | --- |
| `groupId` | Facebook group ID (example: 123456789) | ✅ |
| `maxItems` | Maximum number of members to retrieve (default: 50, max: 1000) | ❌ |

### 🔎 How to Get the Group ID

1. Visit the Facebook group page
2. Look at the URL, for example: `https://www.facebook.com/groups/123456789`
3. The Group ID is the number at the end of the URL: `123456789`

## 📤 Output Data

The Actor returns data in JSON format with the following fields:

```
{
  "id": "5f72315464d4b0012345678",
  "user_id": "1234567890",
  "full_name": "Alex Nguyen",
  "profile_url": "https://facebook.com/1234567890",
  "join_date": "2022-05-15T08:30:00.000Z",
  "is_admin": false,
  "group_id": "123456789"
}
```

### Field Descriptions

- **id**: Unique ID of the record in the database
- **user_id**: Facebook user ID
- **full_name**: Full name of the member
- **profile_url**: URL to the member's profile page
- **join_date**: Time when the member joined the group (if available)
- **is_admin**: Flag indicating whether the member is an administrator
- **group_id**: ID of the Facebook group

## 🎬 Usage Example

### Using the Apify Interface

1. Go to the Actor page on the Apify platform
2. Enter the `groupId` and optionally set the `maxItems` value
3. Click the "Run" button to start collecting data
4. When complete, view the results in the "Dataset" tab

## ⚠️ Notes

- ✅ This Actor only works with public Facebook groups
- ⏱️ Data collection speed may be affected by Facebook's rate limiting policies
- 📜 This Actor is designed to comply with Facebook's Terms of Service and Platform Policies. Please ensure your use of this tool complies with Facebook's policies and terms of service.

## 🔧 Support

If you encounter issues or have questions about using the Actor, please create an issue on GitHub or contact us via email at [mdgjtp1@gmail.com](mailto:mdgjtp1@gmail.com).

## 📝 License

This Actor is distributed under the MIT License.