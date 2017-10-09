**Pygame og Event-ar - _DelayedGenericEvent_**  
Allt í lagi, svo við erum komin með kerfi þar sem það er hægt að hafa eins marga event-a og við viljum, en það er samt eitt mjög mikilvægt sem vantar uppá: Það að geta gert event sem fer ekki í gang um leið og við setjum það. Við viljum oft hafa eitthvað sem bíður í svolitla stund þegar við erum að gera tölvuleiki. Til dæmis gætum við viljað byrja að spila lag 10 sekúndum eftir að leikurinn hefst, eða kannski viljum við stöðva einhvern leik eftir 2 mínútur. Ein hugsanleg lausn á þessu vandamáli í pygame er að nota `pygame.time.set_timer()`.  

    delayedSong = USEREVENT+1  
    pygame.time.set_timer(delayedSong, 10000)  
    while True:  
        ...  
        for event in pygame.event.get():  
            ...  
            if event.type == delayedSong:  
                print("Play song!")  
                pygame.time.set_timer(delayedSong, 0)  # Slekkur á timer eftir að það kveiknar á delayedSong eventinu  
        ...  
Þarna komum við samt inn í sama vandamál og seinast: **Það eru bara 9 event í pygame**. Það er nefnilega ekki hægt að skilgreina **kwargs-a (eins og `code`) með `pygame.time.set_timer()`. Þannig að þá getum við bara haft í mesta lagi 8 delayed event, ef við erum að nota `genericEvent `fyrir allt annað. Þetta er enn og aftur ekki nærri því nógu mikið fyrir flókna og stóra leiki.  
Önnur hugsanleg (en alls ekki góð) lausn væri að einfaldlega nota `pygame.time.``wait`() þegar við fáum eventið:  

    genericEvent = USEREVENT+1  
    pygame.event.post(pygame.event.Event(genericEvent, code='delayedSongStart',))  
    while True:  
        ...  
        for event in pygame.event.get():  
            ...  
            if event.type == genericEvent:  
                if event.code == 'delayedSongStart':  
                    pygame.time.wait(10000)
                    print("Play song!")  
        ...
Þú sérð vonandi af hverju þetta væri hræðileg lausn. Hún stöðvar **alla** vinnslu á kóða í 10 sekúndur. Þetta er alveg augljóslega óásættanlegt. En ef við getum ekki notað `set_timer()`, og ekki `wait()`, hvernig á þá að gera þetta?  
Mín lausn er að nota _threading_.  

Það er að sjálfsögðu góð humynd að reyna að koma í veg fyrir það að nota marga thread-a eins mikið og þú getur, þeir gera það að forrita oft mjög flókið þar sem þú gætir alltaf óvart reynt að breyta einhverjum gögnum sem kannski eru ekki lengur til o.s.frv. Við ætlum samt að nota mjög einfalda útfærslu af threaddum, sem er líka örugg um það að virka innan í game-loopunni. Til að nota _threading_ þarf að sækja það úr default library-inu með:  
`import threading`  
Ef að þið viljið læra meira um threading í python mæli ég með python vefsíðunni sem heldur utan um documentation. Hérna er það fyrir [python 2](https://docs.python.org/2/library/threading.html), og [python 3](https://docs.python.org/3/library/threading.html). Ókei, næst skulum við koma fyrir _DelayedGenericEvent_ í event loop-unni:  

    delayedGenericEvent = USEREVENT+2  
    pygame.event.post(pygame.event.Event(delayedGenericEvent, code='songStart', delay=10.0,))  
    while True:  
        ...  
        for event in pygame.event.get():  
            ...  
            if event.type == delayedGenericEvent:  
                delayTimer = Timer(event.delay, delayedEventHandling, args=(event,))  
                delayTimer.start()  
        ...  
    def delayedEventHandling(event)  
        #gerir eitthvað  
        pass  
Takið eftir því að við erum að nota Timer object. Við látum það bíða í 10 sekúndur og svo kveikjum við á `delayedEventHandling()` aðferðinni og við sendum líka sjálfan eventinn með. Allt í lagi, til að láta þetta virka og gera þetta **thread safe **þurfum við að bæta aftur inn _genericEvent_.  

    genericEvent = USEREVENT+1  
    delayedGenericEvent = USEREVENT+2  
    pygame.event.post(pygame.event.Event(delayedGenericEvent, code='songStart', delay=10.0,))  
    while True:  
        ...  
        for event in pygame.event.get():  
            ...  
            if event.type == delayedGenericEvent:  
                delayTimer = Timer(event.delay, delayedEventHandling, args=(event,))  
                delayTimer.start()  
            if event.type == genericEvent:  
                if event.code == 'songStart':  
                    print("Play song!")  
        ...  
    def delayedEventHandling(event)  
        pygame.event.post(pygame.event.Event(genericEvent, code=event.code,))  
Í þessum kóða búum við til _delayedEvent _með _code='songStart'_ og delay af 10 sekúndum. Innan í event loopunni sækjum við þennan event og notum _Timer _object sem við fáum úr _Threading _til þess að bíða **án þess að stöðva allan leikinn.** Eftir að timerinn klárast sendir hann _eventið_ áfram í `delayedEventHandling()` sem postar eventinn aftur. Síðan að lokum förum við aftur í event loopuna og keyrum 'songStart' eventið.  
**"En Guðni, af hverju keyrum við ekki bara eventið beint úr **`**delayedEventHandling()**`**? Af hverju erum við að pósta annan event?"**  
Þetta gerum við til þess að koma í veg fyrir það að þessi thread sem við búum til með timernum sé ekki að breyta neinum gögnum sem við erum að nota annars staðar þ.e. í öðrum orðum erum við að gera þetta **_thread safe. _**Með því að posta bara event getum við verið viss um það að bara aðal-threaddinn sé að breyta einhverjum gögnum.  
**Lokaorð**  
Það er nánast nauðsyn, finnst mér, að hafa einhverja leið til þess að gera event sem fer ekki alveg strax í gang. Þessi leið til þess að gera það leyfir okkur að nota event queue sem er innbyggt í pygame og auðveldlega, í ekkert allt of miklum kóða, að laga þetta vandamál. Næst förum við í það sem ég tel vera stærsta óleysta vandamálið í pygame: `Timers`.  
Endilega skellið inn einhverjum ummælum ef þið lumið á fleiri pygame brögðum eða ef ykkur finnst ég hafa rangt fyrir mér :)