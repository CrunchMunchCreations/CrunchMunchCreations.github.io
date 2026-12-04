<template>
    <Title>Teams</Title>

    <div class="w-full flex flex-col christmas-bg p-2 lg:p-12 min-h-screen">
        <div class="text-center w-1/2 mx-auto my-12">
            <h1 class="font-header uppercase text-4xl md:text-7xl">Meet the Teams!</h1>
            <!--<p class="text-sm md:text-2xl font-semibold">The teams for the 2026 Chrunchy Christmas event have yet to be announced.</p>-->
        </div>
        <div class="rounded-lg bg-[#04231d] p-2 lg:p-12 w-full sm:w-4/5 md:w-2/3 xl:w-3/4 3xl:w-1/2 mx-auto flex flex-col">
            <TeamInfo name="Team Crimson" id="crimson">
                <TeamMember url="https://www.twitch.tv/nominalgravy" name="Nominalgravy" avatar="nominalgravy"  />
                <TeamMember url="https://www.twitch.tv/pyroscythe" name="Pyroscythe" avatar="pyroscythe"  />
                <TeamMember url="https://www.twitch.tv/idkcayman" name="idkcayman" avatar="idkcayman"  />
            </TeamInfo>
            <TeamInfo name="Team Red" id="red">
                <TeamMember url="https://twitch.tv/dalilred" name="Da Lil Red" avatar="da_lil_red"  />
                <TeamMember url="https://twitch.tv/brookella" name="Brookella" avatar="brookella"  />
                <TeamMember url="https://twitch.tv/leonsbu_" name="LeonSBU" avatar="leonsbu"  />
            </TeamInfo>
            <TeamInfo name="Team Orange" id="orange">
                <TeamMember url="https://twitch.tv/shaunajade" name="ShaunaJade" avatar="shauna"  />
                <TeamMember url="https://twitch.tv/seapeekay" name="Seapeekay" avatar="seapeekay"  />
                <TeamMember url="https://twitch.tv/emykyu" name="Emykyu" avatar="emykyu"  />
            </TeamInfo>
            <TeamInfo name="Team Yellow" id="yellow">
                <TeamMember url="https://twitch.tv/falsesymmetry" name="falsesymmetry" avatar="falsesymmetry"  />
                <TeamMember url="https://twitch.tv/rendogtv" name="Rendog" avatar="rendog"  />
                <TeamMember url="https://twitch.tv/mysticat_" name="mysticat" avatar="mysticat"  />
            </TeamInfo>
            <TeamInfo name="Team Lime" id="lime">
                <TeamMember url="https://twitch.tv/hiimcc" name="HiImCC" avatar="hiimcc"  />
                <TeamMember url="https://twitch.tv/peeporp" name="Peeporp" avatar="peeporp"  />
                <TeamMember url="https://twitch.tv/sinaheh" name="sinaheh" avatar="sinaheh"  />
            </TeamInfo>
            <TeamInfo name="Team Green" id="green">
                <TeamMember url="https://twitch.tv/raddles" name="raddles" avatar="raddles"  />
                <TeamMember url="https://twitch.tv/ladyauro" name="LadyAuro" avatar="ladyauro"  />
                <TeamMember url="https://twitch.tv/yippeekaiday" name="YippeeKaiDay" avatar="yippeekaiday"  />
            </TeamInfo>
            <TeamInfo name="Team Cyan" id="cyan">
                <TeamMember url="https://twitch.tv/lukecraig" name="LukeCraig" avatar="lukecraig"  />
                <TeamMember url="https://twitch.tv/fruitberries" name="fruitberries" avatar="fruitberries"  />
                <TeamMember url="https://twitch.tv/sivianox" name="Sivianox" avatar="sivianox"  />
            </TeamInfo>
            <TeamInfo name="Team Aqua" id="aqua">
                <TeamMember url="https://twitch.tv/jesslolliepop" name="jesslolliepop" avatar="jesslolliepop"  />
                <TeamMember url="https://twitch.tv/katiegobrr" name="KatieGoBrr" avatar="katiegobrr"  />
                <TeamMember url="https://twitch.tv/doovid_" name="Doovid" avatar="doovid"  />
            </TeamInfo>
            <TeamInfo name="Team Blue" id="blue">
                <TeamMember url="https://twitch.tv/kingelffe" name="KingElffe" avatar="kingelffe"  />
                <TeamMember url="https://twitch.tv/sardin4" name="sardina" avatar="sardina"  />
                <TeamMember url="https://twitch.tv/magiksworld" name="Magiksworld" avatar="magiksworld"  />
            </TeamInfo>
            <TeamInfo name="Team Purple" id="purple">
                <TeamMember url="https://twitch.tv/roscumber" name="Roscumber" avatar="roscumber"  />
                <TeamMember url="https://twitch.tv/highkeyoli" name="highkeyoli" avatar="highkeyoli"  />
                <TeamMember url="https://twitch.tv/emilepsi" name="Emilepsi" avatar="emilepsi"  />
            </TeamInfo>
            <TeamInfo name="Team Pink" id="pink">
                <TeamMember url="https://twitch.tv/couriway" name="Couriway" avatar="couriway"  />
                <TeamMember url="https://twitch.tv/rosebeams" name="rosebeams" avatar="rosebeams"  />
                <TeamMember url="https://twitch.tv/president_poundcake" name="President Poundcake" avatar="poundcake"  />
            </TeamInfo>
        </div>
    </div>
</template>

<script lang="ts" setup>
import NavbarLink from "~/components/chrunchy-christmas/NavbarLink.vue";
import TeamInfo from "~/components/chrunchy-christmas/TeamInfo.vue";
import TeamMember from "~/components/chrunchy-christmas/TeamMember.vue";

setPageLayout('chrunchy-christmas');
</script>
