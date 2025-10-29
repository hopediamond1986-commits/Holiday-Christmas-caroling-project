# Holiday-Christmas-caroling-project
import React, { useState, useRef } from 'react';
import { Button } from '@/components/ui/button';

export default function Home() {
    const [musicOn, setMusicOn] = useState(true);
    const audioRef = useRef(null);

    const handleToggleMusic = () => {
        if (!audioRef.current) return;
        if (musicOn) {
            audioRef.current.pause();
        } else {
            audioRef.current.play();
        }
        setMusicOn(!musicOn);
    };

    const songs = [
        { title: 'Jingle Bells', free: true },
        { title: 'Silent Night', free: true },
        { title: 'Let It Snow', free: true },
        { title: 'Frosty the Snowman', free: false },
        { title: 'Deck the Halls', free: true },
        { title: 'Rudolph the Red-Nosed Reindeer', free: true },
        { title: 'Winter Wonderland', free: false },
        { title: 'Have Yourself a Merry Little Christmas', free: true },
    ];

    return (
        <div className="min-h-screen bg-gradient-to-b from-red-100 via-green-50 to-white text-center font-sans">
            <audio ref={audioRef} loop autoPlay>
                <source src="/audio/placeholder-holiday-piano.mp3" type="audio/mpeg" />
            </audio>
            <header className="py-6 bg-gradient-to-r from-red-700 to-green-700 text-white shadow-lg">
                <h1 className="text-3xl font-extrabold">Holiday Karaoke</h1>
                <p className="text-sm mt-1 italic">Sing your favorite holiday classics!</p>
            </header>
            <div className="mt-4">
                <Button onClick={handleToggleMusic}>
                    {musicOn ? 'Turn Music Off' : 'Play Music'}
                </Button>
            </div>
            <section className="mt-10 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 px-6">
                {songs.map((song, idx) => (
                    <div key={idx} className="p-4 bg-white rounded-lg shadow">
                        <h3 className="font-bold">{song.title}</h3>
                        <p>{song.free ? 'Free' : 'Subscriber Only'}</p>
                        <Button disabled={!song.free}>{song.free ? 'Sing Now' : 'Locked'}</Button>
                    </div>
                ))}
            </section>
        </div>
    );
}