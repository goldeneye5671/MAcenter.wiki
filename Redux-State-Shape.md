# Redux store state
```js
{
    session:
        {
            userId:
                {
                    id,
                    first_name
                    last_name,
                    email,
                    bio,
                    martial_art,
                    studio_name,
                    photos: {photo_id, photo_url}
                }
            }
    users:
        [
            {
                userId:
                    {
                        first_name,
                        last_name,
                        email,
                        bio,
                        martial_art,
                        studio_name,
                        photos: {photo_id, photo_url}
                    }
        ]
    studios:
        {
            studioId:
                [
                    {
                        name,
                        martial_art,
                        federation_id,
                        address: {street, city, state, country, zip_code},
                        owner,
                        phone_contact, 
                        email_contact,
                        studio_events: [{title, description, event_date, location}],
                        studio_schedule: [{class_name, start_time, end_time}], 
                        studio_photos: [{}],
                        studio_reviews: [{}]
                    }
                ]
            }
    martialArts: 
        {
            martialAtdId:
                 {
                    name,
                    art_type,
                    difficulty,
                    bio, 
                    region,
                    ranks: {rankId: rank}
                  }
           following: {followingId: {followingName}
        }
}
```