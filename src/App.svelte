<script>
    import Page from "./lib/page.svelte";
    import cross_image from "./assets/img.png";
</script>

<div class="vignette"></div>
<main class="wrapper">
    <Page id="welcomepage">
        <p class="top-note">made with the <span class="underline tiny">human inteligence</span>,
            <br/> <i>given to me by God, my Father</i>

        </p>
        <h1>Merry Christmas!</h1>
        <h2>Christ, our Lord, is born</h2>
    </Page>
    <Page id="page2">
        <p>Today, we rejoice, for to us a child is born, and hope is restored for mankind.</p>
    </Page>
    <Page id="page3">
       <p> The grace of <b>God</b> has come down from Heaven,
           in human form and not with legions of angels or fire,
           but kindness and forgiveness for those who choose to
           lay down their life for Christ.
       </p>
    </Page>
    <Page id="page4">
        <p> Every day we live, let us <em>rejoice</em> and be glad. Let us,
            by our lives and by our speech alike, <strong>spread the Good News</strong>
        </p>
    </Page>
    <Page id="page5">
        <p> Let us remind the world <span class="crossed-out">what</span><br/>
            <span class="highlighted">who</span><br/>
            <span class="much-larger"> <em>Christ</em>mas is about.</span>
        </p>
    </Page>
    <Page id="page6">
        <p>you <i class="underline">also</i> make Christmas special...</p>
        <!-- <p>..</p> -->
        <div class="carrossel">
            <section class="carrossel-element">
                <p> <i> "I thank my God in all my remembrance of you,
                  always in every prayer of mine for you all making
                  my prayer with joy, ..." </i> - Philippians 1:3-4 </p>
            </section>
            <section class="carrossel-element">
                <p> <i> "Two are better than one, because they have
                    a good reward for their toil"</i> - Ecclesiastes
                4:9 </p>
            </section>
            <section class="carrossel-element">
                <p> <i> "With trumpets and the sound of the horn
                    make a joyful noise before the King, the Lord!" </i> - Psalm 98:6 </p>
            </section>
        </div>
    </Page>
    <Page id="page7">
        <h1>Thank you.</h1>
    </Page>
    <Page id="page8">
        <p>and thanks to Him who bled to make you and me family. To the maker of all things, thank You.</p>
    </Page>
    <Page id="page9">
        <img id="image" src={cross_image} alt="art"/>
    </Page>
</main>
