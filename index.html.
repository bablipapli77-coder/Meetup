
document.addEventListener("DOMContentLoaded", () => {

  const chatSearch = document.getElementById("chatSearch");
  const chatList = document.getElementById("chatList");
  const emptyState = document.getElementById("emptyState");
  const chatItems = [...document.querySelectorAll(".chat-item")];
  const chatTabs = [...document.querySelectorAll(".chat-tab")];
  const navItems = [...document.querySelectorAll("[data-section]")];

  const dashboard = document.getElementById("messagesSection");
  const otherSection = document.getElementById("otherSection");
  const otherTitle = document.getElementById("otherTitle");
  const otherDescription = document.getElementById("otherDescription");

  const toast = document.getElementById("toast");

  let currentFilter = "all";
  let toastTimer;

  // NOTIFICATION MESSAGE

  function showToast(message) {
    toast.textContent = message;
    toast.classList.add("show");

    clearTimeout(toastTimer);

    toastTimer = setTimeout(() => {
      toast.classList.remove("show");
    }, 2500);
  }

  // CHAT SEARCH

  function filterChats() {
    const searchValue = chatSearch.value.toLowerCase().trim();
    let visibleCount = 0;

    chatItems.forEach(chat => {
      const name = chat.dataset.name;
      const isUnread = chat.dataset.unread === "true";
      const isGroup = chat.dataset.type === "group";

      const matchesSearch = name.includes(searchValue);

      const matchesFilter =
        currentFilter === "all" ||
        (currentFilter === "unread" && isUnread) ||
        (currentFilter === "groups" && isGroup);

      const visible = matchesSearch && matchesFilter;

      chat.style.display = visible ? "flex" : "none";

      if (visible) visibleCount++;
    });

    emptyState.style.display =
      visibleCount === 0 ? "block" : "none";
  }

  chatSearch.addEventListener("input", filterChats);

  // CHAT FILTER TABS

  chatTabs.forEach(tab => {
    tab.addEventListener("click", () => {

      chatTabs.forEach(item => item.classList.remove("active"));

      tab.classList.add("active");

      currentFilter = tab.dataset.filter;

      filterChats();

    });
  });

  // NAVIGATION

  const sectionInformation = {
    messages: {
      title: "Your messages",
      description: "Stay close to the people who matter."
    },

    discover: {
      title: "Discover your people.",
      description: "Explore new connections, personalities and people who share your interests."
    },

    reels: {
      title: "Moments worth sharing.",
      description: "A space for short videos, creativity and everyday moments."
    },

    communities: {
      title: "Find your community.",
      description: "Connect with people who share your passions and interests."
    },

    saved: {
      title: "Your saved space.",
      description: "Keep your favourite things and moments close."
    },

    settings: {
      title: "Make it yours.",
      description: "Your preferences, your profile and your Meetup experience."
    }
  };

  function openSection(section) {

    const info = sectionInformation[section];

    if (!info) return;

    document.querySelectorAll(".nav-item, .mobile-nav button")
      .forEach(item => {
        item.classList.toggle(
          "active",
          item.dataset.section === section
        );
      });

    if (section === "messages") {
      dashboard.style.display = "grid";
      otherSection.style.display = "none";
    } else {
      dashboard.style.display = "none";
      otherSection.style.display = "flex";

      otherTitle.textContent = info.title;
      otherDescription.textContent = info.description;
    }

    window.scrollTo({
      top: 0,
      behavior: "smooth"
    });
  }

  navItems.forEach(item => {
    item.addEventListener("click", () => {
      openSection(item.dataset.section);
    });
  });

  // BACK TO MESSAGES

  document.getElementById("backToMessages")
    .addEventListener("click", () => {
      openSection("messages");
    });

  // NEW MESSAGE

  document.getElementById("newMessage")
    .addEventListener("click", () => {
      showToast("New messaging will be connected soon.");
    });

  // PROFILE AND NOTIFICATIONS

  document.getElementById("notifications")
    .addEventListener("click", () => {
      showToast("You're all caught up!");
    });

  document.querySelector(".more-btn")
    .addEventListener("click", () => {
      showToast("Profile settings coming soon.");
    });

  // DISCOVER

  document.getElementById("discoverButton")
    .addEventListener("click", () => {
      openSection("discover");
    });

  document.getElementById("explorePremium")
    .addEventListener("click", () => {
      showToast("More Meetup experiences coming soon.");
    });

  // STORY INTERACTIONS

  document.getElementById("addStory")
    .addEventListener("click", () => {
      showToast("Story creation is coming soon.");
    });

  document.getElementById("allStories")
    .addEventListener("click", () => {
      openSection("reels");
    });

  document.querySelectorAll(".story:not(.add-story)")
    .forEach(story => {
      story.addEventListener("click", () => {
        const name = story.querySelector("span").textContent;
        showToast(name + "'s story selected.");
      });
    });

  // ONLINE PEOPLE

  document.querySelectorAll(".online-person")
    .forEach(person => {
      person.addEventListener("click", () => {
        const name = person.querySelector("strong").textContent;
        showToast("Opening " + name + "'s profile.");
      });
    });

  // CHAT SELECTION

  chatItems.forEach(chat => {
    chat.addEventListener("click", () => {

      const name = chat.dataset.name;

      showToast(
        "Conversation with " +
        name.replace(/\b\w/g, letter => letter.toUpperCase()) +
        " selected."
      );

      // Mark conversation as read in this demo.
      chat.dataset.unread = "false";

      const badge = chat.querySelector(".unread-badge");

      if (badge) {
        badge.remove();
      }

    });
  });

  // FILTER BUTTON

  document.getElementById("filterChats")
    .addEventListener("click", () => {

      const unreadTab = document.querySelector(
        '.chat-tab[data-filter="unread"]'
      );

      unreadTab.click();

    });

  // KEYBOARD SHORTCUT: CTRL/CMD + K

  document.addEventListener("keydown", event => {

    if (
      (event.ctrlKey || event.metaKey) &&
      event.key.toLowerCase() === "k"
    ) {

      event.preventDefault();

      chatSearch.focus();

    }

    if (event.key === "Escape") {
      chatSearch.blur();
      chatSearch.value = "";
      filterChats();
    }

  });

  // INITIALIZE

  filterChats();

  console.log("Meetup dashboard initialized successfully.");

});
