This document details the types of tests conducted for our application.

**Test Scenario: cURL authentication**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 9/25/2025 | Pass | 200 ok  |
| 10/15/2025 | Fail | Token not properly stored, failed to log in after reloading app  |
| 10/19/2025 | Pass | 200 ok, able to log in with previous credentials when reloading app  |
| 11/14/2025 | Pass |  |

**Test Scenario: Database updates with each Sign Up**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/20/2025 | Pass |  |
| 11/14/2025 | Pass |  |

**Test Scenario: Loading service cards on Home and MyBookings**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/20/2025 | Fail | showing every detail but the images and provider's name |
| 10/21/2025 | Pass |  |
| 11/12/2025 | Fail | service images do not appear |
| 11/24/2025 | Pass | Host on the same machine for local media storage |

**Test Scenario: User can book service**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/20/2025 | Fail | Incorrect booking time from what the service provider had created |
| 10/27/2025 | Fail | Incorrect booking time from what the service provider had created |
| 10/28/2025 | Pass |  |
| 11/14/2025 | Pass |  |

**Test Scenario: User can list a service**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/20/2025 | Pass |  |
| 11/14/2025 | Pass |  |

**Test Scenario: User can search for and filter services on Home screen**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 11/14/2025 | Pass |  |

**Test Scenario: User can edit a service listing**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 11/14/2025 | Pass |  |

**Test Scenario: Display accurate location in maps**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/21/2025 | Fail | Only if the service provider did not type the exact location |
| 10/29/2025 | Pass | Added a dropdown of all locations on campus |
| 11/14/2025 | Pass | Client can see directions to service location |

**Test Scenario: User contact information is available to others**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 11/14/2025 | Pass | can do so in Service/Booking Details |

**Test Scenario: User can save a service**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/29/2025 | Fail | Icon changes, but not adding service correctly to page |
| 11/4/2025 | Fail | Saved, but the heart isn't consistent in showing it saved (filled out heart icon showing empty) |
| 11/5/2025 | Pass | Filled out heart is showing after the screen is switched |
| 11/10/2025 | Fail | Saved, but the heart isn't consistent in showing it saved (filled out heart icon showing empty) |
| 11/14/2025 | Pass |  |

**Test Scenario: Upload and display profile picture and save everything on the profile screen**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 10/27/2025 | Pass | |
| 10/28/2025 | Fail | if try to upload a different image, it saves the image but gives a warning |
| 10/29/2025 | Pass | fixed so uploading image works after logging into existing user |
| 10/31/2025 | Fail | displays but overwrites the entire page (user information is erased) |
| 11/3/2025 | Fail | displays but overwrites the entire page (user information is erased) |
| 11/11/2025 | Pass | fixed via patch (nothing is overwritten/wiped once pfp is saved) |
| 11/11/2025 | Fail | Unable to access profile screen after adding a service |
| 11/14/2025 | Pass | accessible after bug fix in Profile |

**Test Scenario: Delete bookings (client and user's)**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 11/7/2025 | Fail | Deletes but displays error |
| 11/10/2025 | Pass | Removed the double call to delete (preventing the error from displaying) |
| 11/14/2025 | Pass | appointment slot reappears after deletion |

**Test Scenario: User can log out of account**
| Test Date | Pass/Fail | Notes |
|--------------|------------|------------|
| 11/14/2025 | Pass |  |

